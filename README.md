# SolidCraft TEST

Ce dépôt ne contient que le workflow de compilation et de déploiement. Le code est récupéré dans la branche `pedagogie/recette` du dépôt `techno-melh-xyz/modelisation-3d`.

Le site de recette est indépendant de la production. Le plugin Moodle 0.7.1-alpha fournit des profils TEST séparés.

## Premier déploiement

- Ouvrir Settings → Pages. Sélectionner GitHub Actions comme Source.
- Aller dans Actions → Publier SolidCraft TEST → Run workflow (branche main). Si une exécution est déjà en cours, attendre son résultat.
- Une fois le déploiement terminé, ouvrir https://techno-melh-xyz.github.io/modelisation-3d-test/app/

## Nouvelle version de recette

Mettre à jour la branche `pedagogie/recette` du dépôt SolidCraft puis relancer Run workflow dans ce dépôt. Le commit compilé est consultable dans `source-commit.txt` sur GitHub Pages.

Ce dépôt n'installe aucun composant Moodle et ne publie jamais sur modelisation-3d.techno-melh.fr.
