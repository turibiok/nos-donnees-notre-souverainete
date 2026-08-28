# Nos données, notre souveraineté

Page web du support de la **Communication 1** du FGI Bénin, en collaboration avec ISOC Bénin :
*protection de la vie privée et souveraineté des données à l'ère de l'intelligence artificielle.*

Présenté par **Mahuvivi Turibio KEKE** — rencontre des jeunes de la commune.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | La page complète : contexte, objectifs, discours, déroulé minuté, trois modules, débat, conclusion, glossaire, repères juridiques |
| `favicon.svg` | Icône d'onglet |
| `vercel.json` | En-têtes de sécurité, cache, URLs propres |
| `robots.txt` | Indexation autorisée, collecte par les robots d'IA refusée |
| `telechargements/` | Les trois formats du support : PPTX, DOCX, PDF |

Aucune dépendance, aucune étape de build : c'est un site statique. Les seules ressources
externes sont les polices Google Fonts (Bricolage Grotesque, Source Serif 4, IBM Plex Mono).

## Déployer sur Vercel

### Option 1 — depuis ce dossier, en ligne de commande

```bash
npx vercel --cwd "web-fgi"
```

La première exécution demande de se connecter, puis de confirmer le projet. Pour publier en
production :

```bash
npx vercel --cwd "web-fgi" --prod
```

### Option 2 — depuis un dépôt Git

1. Pousser ce dossier dans un dépôt GitHub, GitLab ou Bitbucket.
2. Sur [vercel.com/new](https://vercel.com/new), importer le dépôt.
3. Laisser **Framework Preset** sur `Other`, ne rien saisir dans *Build Command* ni
   *Output Directory* — si le dossier `web-fgi` n'est pas à la racine du dépôt, l'indiquer
   dans **Root Directory**.
4. Déployer. Chaque `git push` redéploie ensuite automatiquement.

## Prévisualiser en local

```bash
npx serve "web-fgi"
```

Puis ouvrir l'adresse affichée. Un simple double-clic sur `index.html` fonctionne aussi, à ceci
près que les liens de téléchargement en `/telechargements/...` supposent une racine de site :
ils ne se résolvent correctement qu'à travers un serveur.

## Personnaliser

- **Couleurs et typographie** : tous les jetons sont regroupés dans le bloc `:root` en haut de
  la feuille de style de `index.html`, avec leurs équivalents pour le thème sombre juste après.
- **Thème** : la page suit le réglage du système ; le bouton de la barre supérieure permet un
  choix explicite, mémorisé dans le navigateur du visiteur.
- **Impression** : la barre de navigation, le sommaire latéral et la section des téléchargements
  sont masqués à l'impression. `Ctrl+P` produit directement un document propre.
- **Robots d'IA** : pour autoriser un robot, retirer sa ligne `Disallow` dans `robots.txt`.

## À vérifier avant diffusion officielle

Les éléments juridiques datés — montants d'amendes, dates d'entrée en application, intitulés
de textes et d'affaires — doivent être confirmés par le FGI Bénin. Les affaires judiciaires en
cours peuvent évoluer entre la préparation et la tenue de la séance.
