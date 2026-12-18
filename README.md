# Yoga Campus - site HTML/CSS (SAÉ Web)

Site du studio Yoga Campus, codé d'après la maquette 2 validée par le client.
Uniquement du HTML et du CSS. En ligne : https://vxmp44.github.io/yoga-campus/ (ou double-cliquer sur `index.html`).

## Fichiers

- `index.html` : accueil
- `cours.html` : les 4 cours
- `planning.html` : le planning de la semaine
- `tarifs.html` : les formules et les prix
- `contact.html` : le formulaire de contact
- `mentions-legales.html` : mentions légales et confidentialité
- `css/style.css` : le style de toutes les pages
- `assets/` : logo, icônes, photos

## Comment c'est fait

- Pages, header et footer réalisés par l'équipe projet, puis fusionnés dans un seul CSS.
- Le header et le footer sont les mêmes sur toutes les pages. La page en cours a la classe `actif` dans le menu.
- Toutes les couleurs sont dans des variables en haut du CSS (`var(--foret)`, `var(--soleil)`...).
- Polices du moodboard : Josefin Sans (titres) et Inria Serif (texte), via Google Fonts.
- Les cartes sont rangées avec `display: grid` (`trois-colonnes`, `liste-cours`, `liste-tarifs`...).
- Le header et le footer utilisent `display: grid`, le bandeau d'accueil `display: flex`.
- Responsive : un seul `@media (max-width: 800px)` à la fin du CSS. Sur téléphone, tout passe sur une colonne.

## Droits

- Photos libres de droits (licence CC0, StockSnap et rawpixel), auteurs cités dans les mentions légales.
- Logo fait par l'équipe. Polices Google Fonts (licence libre).
- Studio, avis, e-mail et réseaux sociaux fictifs.
