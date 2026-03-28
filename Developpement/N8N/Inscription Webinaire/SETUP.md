# Setup - Workflow WebinarJam → HubSpot via Gmail Group

## Architecture du workflow

```
[Gmail Trigger] → [Parse Email] → [API WebinarJam: Webinaires] → [Trouver Webinaire]
 (polling 1min)                                                        │
                                                      ┌───────────────┼───────────────┐
                                                      ▼ OUI                           ▼ NON
                                      [API WebinarJam: Registrants]        [Fin (erreur)]
                                                │
                                      [Mapper UTMs → HubSpot]
                                                │
                                      [HubSpot Upsert Contact]
                                                │
                                          [Fin (succes)]
```

## Declencheur

Le workflow surveille les emails non lus recus sur le groupe Google :
**lvg-inscriptions-webinaires@oxcps.com**

- Polling toutes les **1 minute**
- Filtre : `to:lvg-inscriptions-webinaires@oxcps.com` + emails non lus
- Les emails traites sont automatiquement marques comme **lus** (evite les doublons)

## Etape 1 — Importer le workflow dans N8N

1. Ouvrir N8N
2. Menu **Workflows** → **Import from File**
3. Selectionner `workflow-webinarjam-hubspot.json`

## Etape 2 — Configurer les credentials

### Gmail OAuth2 (pour le trigger)

Le compte Google utilise doit avoir acces au groupe `lvg-inscriptions-webinaires@oxcps.com`.

**Option A — Acces delegue (recommande pour un groupe Google)**
1. Google Admin Console → Groups → selectionner le groupe
2. Verifier que le compte utilise pour N8N est **membre** du groupe
3. Activer "Recevoir les emails du groupe" pour ce membre

**Option B — Transfert automatique**
1. Dans les parametres du groupe Google, configurer un transfert vers un compte Gmail que N8N surveille

**Configurer le credential dans N8N :**
1. Ouvrir le noeud **Gmail Trigger - Groupe Inscriptions**
2. Cliquer sur "Create New Credential"
3. Selectionner **Gmail OAuth2**
4. Suivre le flow OAuth avec le compte qui a acces au groupe
5. Scopes necessaires : `gmail.readonly`, `gmail.modify` (pour marquer lu)

### HubSpot (Private App Token)
1. Dans HubSpot → Settings → Integrations → Private Apps
2. Creer une Private App avec les scopes :
   - `crm.objects.contacts.read`
   - `crm.objects.contacts.write`
3. Copier le token
4. Dans N8N, ouvrir le noeud **HubSpot - Upsert Contact**
5. Configurer le credential "HubSpot App Token" avec ce token

## Etape 3 — Activer et tester

1. **Activer** le workflow dans N8N
2. Envoyer un email de test au groupe avec ce format :

```
Webinar: Atelier L'equation de la Richesse
Webinar event date: dimanche, 29 mars 2026 20:00 (GMT +1:00)
Attendee email: test@example.com
Attendee name: Jean Dupont
Attendee phone: (+33)612345678
```

3. Attendre ~1 minute que le polling detecte l'email
4. Verifier l'execution dans N8N → Executions

## Gestion des doublons

Le workflow evite de retraiter les emails grace a :
- **Filtre sur les non-lus** : seuls les emails non lus sont traites
- **Marquage automatique comme lu** : des qu'un email est traite, il est marque lu
- Resultat : chaque email n'est traite qu'**une seule fois**

## Mapping UTM → HubSpot

| UTM source/medium contient | `hs_latest_source` |
|---|---|
| facebook, instagram, tiktok, linkedin, youtube | `PAID_SOCIAL` |
| google, cpc | `PAID_SEARCH` |
| email, newsletter | `EMAIL_MARKETING` |
| organic | `ORGANIC_SEARCH` |
| referral | `REFERRALS` |
| direct | `DIRECT_TRAFFIC` |
| autre | `OTHER_CAMPAIGNS` |

## Notes

- La cle API WebinarJam est en dur dans le workflow. Pour plus de securite, la deplacer vers une variable d'environnement N8N.
- Le workflow gere le cas ou les UTM sont tous vides : le contact est quand meme cree/mis a jour sans les champs UTM.
- Si le webinaire n'est pas trouve dans l'API WebinarJam, l'execution s'arrete sans erreur (noeud "Fin"). Consultez les executions N8N pour identifier les cas non traites.
