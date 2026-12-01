---
tags:
  - btech
  - btech-web-dev
  - btech-web-dev-51-lil
  - exercise
date: 2026-12-01
---

# Charte graphique

> ℹ️ Ce fichier est **à compléter** par le web designer, puis à placer dans le dossier du site. Les parties marquées ✏️ sont à remplir. Les autres sont **déjà décidées** : ce sont les standards de la charte des exercices précédents (jour 11).

## Comment relever une valeur sur le vrai site ?

Ouvrez un "vrai" site, puis l'inspecteur :

1. **Une couleur** : sélectionnez l'élément, puis cherchez `color` ou `background-color` dans l'onglet **"Computed"**. La valeur est souvent en `rgb(...)` : cliquez sur le petit carré de couleur dans l'onglet **"Styles"**, il affiche aussi la valeur en hexadécimal.
2. **Une police** : sélectionnez un texte, puis cherchez `font-family` dans l'onglet **"Computed"**.
3. **Un arrondi** : sélectionnez un bouton ou une image, puis cherchez `border-radius`.

> 💡 Inutile de tout comprendre dans le code : on ne lit que le **résultat**, élément par élément.

## Les couleurs ✏️

| Rôle                        | Valeur    | Où l'avez-vous trouvée ? |
| --------------------------- | --------- | ------------------------ |
| Couleur principale          | `#f8aa24` | h1                       |
| Couleur d'accent            | `#1d342e` | h2                       |
| Fond de la page             | `#fffadd` | bc                       |
| Fond secondaire (cartes...) | `#1d342e` | bcc                      |
| Texte                       | `#333`    | color                    |

### L'accessibilité : le niveau AAA

Chaque texte doit être **très** lisible sur son fond. On vise le niveau le plus exigeant des règles d'accessibilité (WCAG) : le niveau **AAA**.

> ⚠️ Une couleur du vrai site n'atteint pas le niveau AAA ? On l'**ajuste** (un peu plus foncée, ou un peu plus claire) jusqu'à avoir un score correct. Notez l'ancienne valeur dans la colonne "Où l'avez-vous trouvée ?" du tableau.

## Les polices ✏️

| Usage  | Police (avec sa police de secours) |
| ------ | ---------------------------------- |
| Titres | "Made Soulmaze", sans-serif        |
| Textes | Sora, sans-serif                   |

> ℹ️ Le vrai site utilise peut-être une police qui n'est pas installée sur votre ordinateur. Dans ce cas, choisissez une police **proche**, parmi celles du système, et notez-la ici. Peut-être a-t-elle même déjà une police de secours !

## Les espacements)

Pour `padding`, `gap` et `margin` : une seule échelle, la grille de 8.

| Nom        | Valeur |
| ---------- | ------ |
| très petit | `4px`  |
| petit      | `8px`  |
| moyen      | `16px` |
| grand      | `24px` |
| très grand | `32px` |
| énorme     | `48px` |

## Les tailles de texte

| Nom         | Valeur | Usage habituel              |
| ----------- | ------ | --------------------------- |
| petit       | `14px` | mentions, légendes, crédits |
| normal      | `16px` | paragraphes                 |
| sous-titre  | `24px` | `h2`                        |
| titre       | `32px` | `h1`                        |
| grand titre | `48px` | titre d'une bannière        |

**Interligne** des paragraphes : `1.5`.

## Les arrondis ✏️

Observez un site : ses boutons et ses images sont-ils carrés, légèrement arrondis, très arrondis ? Choisissez dans l'échelle de la charte.

| Élément | Arrondi choisi (léger `4px`, moyen `8px`, "pilule" `999px`, ou aucun) |
| ------- | --------------------------------------------------------------------- |
| Boutons | 4px                                                                   |
| Cartes  | aucun                                                                 |
| Images  | aucun                                                                 |

## Les composants ✏️

Listez les composants de votre site, avec le nom de leur classe et de leurs variantes. Toute l'équipe utilise **ces noms**.

| Composant                 | Classe de base | Variantes        |
| ------------------------- | -------------- | ---------------- |
| Bouton                    | `.bouton`      | `.bouton-second` |
| Carte                     | `.card`        | `.card-second`   |
| Bandeau "projet étudiant" | `.banner`      | `.banner-second` |
|                           |                |                  |
