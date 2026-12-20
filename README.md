# HorizonTB

**HorizonTB** est une barre de tâches alternative et modulaire pour Windows et Linux, écrite en C++ avec Qt 6.
Chaque composant (horloge, météo, batterie) est un widget autonome et indépendant.

![La barre HorizonTB : météo à gauche, heure et date à droite](docs/capture.png)

## Fonctionnalités

- **Widget Horloge** : Affichage de l'heure et de la date.
- **Widget Météo** : Affichage de la météo avec une petite icône.
- **Widget Batterie (Linux uniquement)** : Affichage du pourcentage de batterie restante sur un PC portable.

## Plateformes testées

- Windows 11
- Linux (CachyOS, KDE Plasma)

## Stack technique

- **Langage** : C++17
- **Framework** : Qt 6 (modules Widgets et Network)
- **Build** : CMake

## Architecture du projet

```text
HorizonTB/
├── main.cpp                 # Point d'entrée
├── mainwindow.cpp / .h      # Fenêtre principale (conteneur de la barre)
├── widgethorloge.cpp / .h   # Widget d'affichage de l'heure
├── widgetmeteo.cpp / .h     # Widget météo (requête réseau + lecture du JSON)
├── widgetbatterie.cpp / .h  # Widget batterie (Linux)
├── docs/                    # Captures d'écran
├── CMakeLists.txt           # Configuration CMake
└── README.md
```

## Récupérer le projet

1. Cloner le dépôt :
   ```cmd
   git clone https://github.com/tom-legros/HorizonTB.git
   ```

---
*Développé avec passion par **Tom Legros** en C++ avec Qt 6.*
