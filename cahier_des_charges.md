# Cahier des charges

## Introduction

Pour ce projet nous avons décidé de reproduire l’application mobile Instagram car c’est un réseau social de partage à la fois personnel et professionnel. Il donne accès à des photos éphémères et permanentes ainsi que de courtes vidéos. Il est très répandu chez les jeunes de 18 à 35 ans dans le monde entier.

## Spécifications fonctionnelles

### Accueil

Lorsque l’on ouvre l’application Instagram, on arrive directement sur la page d’accueil. Celle-ci est composée d’un fil de posts. Un post comprend une ou plusieurs images, une phrase de description du post et a été posté par un utilisateur. Un post peut comporter des commentaires ainsi que des “like” qui permettent sur l’application instagram réelle d’interagir avec la personne ayant fait ce post.
Une deuxième partie majeure visible sur l’accueil est la partie des stories. <br>
On retrouve également en haut de la page une barre de navigation comprenant le logo Instagram ainsi que différents boutons dont celui permettant d’accéder aux messages (voir partie messages). <br>
Enfin sur le bas de la page se situe une autre barre de navigation comprenant des boutons et notamment le bouton permettant d’accéder au profil de l’utilisateur.

### Stories

Les stories représentent une publication temporaire d’un utilisateur qui se matérialise comme une barre de navigation composée de bulles, chaque bulle représentant la ou les stories d’un utilisateur (s’il y en a). Sous chaque bulle on retrouve le nom de l’utilisateur auteur de la story. On peut cliquer sur chaque bulle pour afficher l’image correspondant à une story.

### Messages

Les messages sont présentés sous forme d’une liste composée de profils utilisateurs et du dernier message avec ce dernier. Le profil utilisateur comprend la photo dans une bulle ainsi que le nom de l’utilisateur. En haut de l’écran on retrouve différents boutons ainsi que le nom de l’utilisateur, suivi d’une barre de recherche.

### Profil

Le profil présente tout ce qui concerne l’utilisateur.  En haut de l’écran on retrouve une barre de navigation avec le nom de l’utilisateur, ainsi que différents boutons. En dessous de cette barre on peut voir une barre avec la photo de profil de l’utilisateur ainsi que des informations sur ce dernier : son nombre de publications, son nombre de followers (abonnés) ainsi que le nombre de comptes suivis par l’utilisateur. On retrouve également juste en dessous la “bio” (description du compte) ainsi que le nom complet de l’utilisateur. On a ensuite un bouton de modification de profil. Encore en dessous, on retrouve une barre de navigation consacrée à l’affichage des stories à la une, stories que l’utilisateur a décidé de laisser affichées sur son compte. <br>
La partie principale de l’onglet profil utilisateur est la partie consacrée aux publications que l’utilisateur a faites. Ces anciennes publications apparaissent dans une liste sous forme de grille, où on aperçoit l’image des publications.

### Recherche

La page recherche comprend une barre de recherche (située en haut de la page) et un fil d’actualité composé de publications qui pourrait potentiellement intéresser l’utilisateur. Le fil d’actualité se présente sous forme d’une grille scrollable à 3 colonnes.

## Spécifications techniques

Nous définissons d’abord 4 classes représentant les 4 pages principales :

- page d’accueil
- page de recherche
- page de profil
- page de messages

La page d'accueil sera divisée en 2 gros widgets correspondant respectivement aux stories et aux publications.

La page de recherche fera appel à une nouvelle classe représentant le fil de publications lors d’un clic sur une photo.

La page de profil sera divisée en 2 gros widgets : un pour les informations du profil et un pour la grille de publication. Elle fera appel à une nouvelle classe représentant le fil de publications lors d’un clic sur une photo de la grille de publications.

Il sera possible d’ajouter une nouvelle classe pour définir le formulaire de connexion.
