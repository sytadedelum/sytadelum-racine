# Bulletin de racine SYTADELUM — ancrage de confiance indépendant

Ce bulletin fige les **ancres de confiance** d'un registre SYTADELUM pour qu'un
tiers (juge, auditeur, partenaire) puisse les vérifier **sans faire confiance à
l'opérateur**. Il contient :

- `racine_cle_journal` : identité (`key_id`) de la clé du tout premier événement ;
- `empreinte_verificateur` : SHA-256 de l'outil `verifier_dossier.py` de référence ;
- `empreinte_tete` + `nombre_evenements` : état du journal à la date du bulletin.

## Pourquoi c'est important

Le vérificateur indépendant part de ces deux ancres. Si elles ne sont publiées que
par l'opérateur, rien n'empêche celui-ci d'en publier de fausses. En ancrant ce
bulletin **hors de son contrôle**, on rend ce tour impossible.

## Où publier ce bulletin (supports hors du contrôle de l'opérateur)

1. **OpenTimestamps / Bitcoin** — le fichier `empreinte_bulletin.txt.ots` (s'il est
   présent) prouve que le bulletin existait à une date, inscrite dans Bitcoin.
   Vérifier : `ots verify empreinte_bulletin.txt.ots`.
2. **Forge publique** (GitHub/GitLab) — publier `bulletin_racine.json`,
   `empreinte_bulletin.txt` et le `.ots` dans une **release signée et taguée** :
   la forge horodate publiquement, et la signature atteste l'auteur.
3. **Huissier / notaire** — déposer une fois le bulletin (papier + numérique) pour
   une force probante opposable.

> Idéalement, publier via **plusieurs entités indépendantes** (témoins croisés) :
> la falsification supposerait une collusion de toutes.

## Comment un tiers vérifie

1. Recalcule l'empreinte du bulletin et la compare à `empreinte_bulletin.txt` :
   `shasum -a 256 bulletin_racine.json` (après re-sérialisation canonique).
2. `ots verify empreinte_bulletin.txt.ots` → date d'inscription Bitcoin.
3. Compare `racine_cle_journal` à celui de tout dossier de preuve (`MANIFESTE.json`).
4. Compare `empreinte_verificateur` à `shasum -a 256 verifier_dossier.py`.

> Vocabulaire prudent : **trace vérifiable**, **antériorité attestée**, jamais
> « preuve inviolable ».
