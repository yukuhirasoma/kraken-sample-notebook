# kraken-sample-notebook

Exemple de job **notebook** pour Kraken. Type détecté : `notebook` (`main.ipynb` à la racine).

Le notebook lit `data/stations.csv` et écrit `output/summary.csv` (une ligne par statut). La cellule `parameters` (`SOURCE`, `OUTPUT_DIR`) est remplacée par `papermill`.

## Lancer en local

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt papermill ipykernel
mkdir -p output
.venv/bin/papermill main.ipynb output/main-executed.ipynb
```

Attendu : le fichier `output/summary.csv` est créé (une ligne par statut), et le notebook exécuté est dans `output/main-executed.ipynb` (c'est lui que la CI garde en artefact). Le message `Écrit : …` est affiché par la cellule du notebook, pas par `papermill`.

## Limites

Ce dépôt n'a pas de `Dockerfile` : il ne passe pas tel quel le workflow du Lab 3b. Il sert à la détection des types, aux tests du projet et à la soutenance.
