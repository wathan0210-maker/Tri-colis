# Centre de tri de colis : simulation en C avec processus, threads et tubes

Un projet de **programmation système** en C : simuler un centre de tri postal où plusieurs unités travaillent en parallèle, en faisant communiquer des processus et des threads par tubes (*pipes*) et signaux Unix.

Projet de 2ᵉ année de BUT Informatique (SAÉ « Système »), prévu à trois. Langage : **C**, sur Linux.

> **État du dépôt :** le projet en est à ses premières étapes. Le sujet et l'architecture sont posés et décrits ci-dessous ; le code présent est un premier exercice de communication par tubes, pas encore le centre de tri complet.

## L'idée

Des colis arrivent un par un. Chacun a un identifiant, une zone de destination (A, B ou C) et un poids. Le centre doit vérifier qu'il est valide, l'envoyer vers la bonne zone, mettre à jour les statistiques de la zone et celles du centre entier. Les trois zones travaillent en même temps. La simulation s'arrête après 20 colis valides, ou quand l'utilisateur tape `QUIT`.

L'utilisateur pilote tout avec trois commandes : `COLIS <id> <destination> <poids>`, `ETAT` et `QUIT`. Une commande invalide ne doit jamais faire planter le programme.

## Pourquoi c'est intéressant

Le centre de tri n'est qu'un prétexte. Ce que le projet fait travailler, c'est la façon dont un système d'exploitation permet à plusieurs programmes de **s'exécuter en parallèle et de se parler sans se marcher dessus** : créer des processus, lancer des threads, faire passer des données d'un point à un autre, et arrêter proprement tout ce monde.

## L'architecture prévue

Trois processus, qui se parlent par des **tubes nommés** :

```
Utilisateur → [Main] ──tube nommé──> [TRI] ──tube nommé──> [Affichage]
                  ↑___________ signaux ___________↓
```

- **Main** lit les commandes au clavier et les transmet.
- **TRI** fait tout le travail, avec **6 threads** :
  - un thread principal qui crée les autres, lit le tube venant de Main et gère `QUIT` ;
  - un thread *Tri & Routage* qui valide chaque colis et l'envoie vers sa zone ;
  - trois threads *Zone A, B, C*, un par zone, qui reçoivent leurs colis par des **tubes anonymes** et tiennent leurs statistiques ;
  - un thread *Supervision* qui rassemble les infos des zones, compte jusqu'à 20 et envoie l'état courant à l'affichage.
- **Affichage** montre l'état du centre dans la console et garde l'historique des colis dans un fichier journal.

Le choix du mécanisme de communication entre les zones et la supervision (mutex, sémaphores, variables de condition…) est laissé libre par le sujet, à condition de le justifier.

## Ce qui est fait

- Le **sujet** est dans le dépôt (`Sujet Moodle/`).
- Un premier fichier `src/pipes.c` explore le mécanisme de base : deux processus qui s'écrivent chacun leur tour dans un tube, en se donnant la main par un second petit tube de signalisation. C'est le principe de la « sonnette » qui servira à synchroniser les composants du centre.
- Une structure de projet avec en-têtes (`includes/`) et un `MAKEFILE` à compléter.

Ce premier fichier n'est pas encore complet : il ne compile pas en l'état.

## Ce qu'il reste à faire

L'ensemble des trois processus et des six threads, la validation des colis, les statistiques, le journal, et l'arrêt propre par signaux.

## Ce que j'ai fait

J'ai mis en place le dépôt, intégré le sujet, et écrit le premier exercice sur les tubes (`pipes.c`). C'est la base sur laquelle le reste devait s'appuyer.

## Compétences visées

Création de processus (`fork`), tubes anonymes et nommés, threads POSIX, synchronisation, signaux, gestion propre des erreurs d'appels système.
