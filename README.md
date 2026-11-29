# Encaissements

Application web mobile pour suivre les recettes et les dépenses d'un compte Mobile Money à partir des SMS reçus.

- Coller un ou plusieurs SMS puis **Valider** : chaque opération est rangée à sa date et son heure.
- Le solde se cale sur le solde indiqué dans chaque SMS ; un écart entre deux SMS crée une ligne « Écart à justifier », qui disparaît quand les SMS manquants arrivent.
- Chaque opération est classée **Pro** ou **Perso**, avec une catégorie ; les encaissements pro sont rattachés à un client.
- Statistiques des 6 derniers mois, fiche client sur 12 mois.
- Anglais, français, kinyarwanda.

## Fonctionnement technique

- Une seule page (`index.html`), hébergée sur GitHub Pages.
- Comptes et données : Supabase (projet `douane-annick`). Chaque utilisateur ne lit et n'écrit que ses propres données (table `user_docs`, sécurité au niveau des lignes).
- La clé présente dans `index.html` est la clé publique (« publishable ») de Supabase : elle est faite pour être visible.
