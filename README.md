# container

Pack XBee qui installe Podman et la commande `xbee-container`. Elle construit
l'application d'un `Dockerfile` dans l'image de la machine, puis la lance.

`xbee new app` écrit pour vous un pack qui l'utilise. Voir
[Déployer un Dockerfile](https://xbee.io/cloud/scaleway-dockerfile/).

## Utilisation

```yaml
require: ubuntu:24.04
dependency: container
port: 8080
var:
  xbee:
    resources: ../../..   # dossier du Dockerfile, filtré par .dockerignore
in:
  API_KEY: !Secret
volume: /var/lib/app/data
provision:
  - shell: xbee-container build "{{ .xbee.resources }}"
up:
  secret-env:
    API_KEY: "{{ .API_KEY }}"
  cmd:
    - xbee-container start --port 8080 --volume /var/lib/app/data:/data --env API_KEY
boot: xbee-container resume
health: xbee-container check /
down: xbee-container stop
```

| Commande | Rôle |
| --- | --- |
| `build <dossier>` | construit le `Dockerfile` pendant la création de l'image |
| `start --port <port>` | lance le conteneur ; rien n'est interrompu si rien n'a changé |
| `… --local` | n'écoute que sur la machine, derrière un proxy comme le pack `caddy` |
| `… --volume <dossier>:<chemin>` | garde un dossier de l'application ; vide, il reçoit les fichiers et les droits de l'image |
| `… --env <NOM>` | transmet une variable, sans montrer sa valeur dans la liste des processus |
| `resume` | relance le même conteneur au redémarrage de la machine, sans les secrets |
| `port` | port de l'application sur la machine |
| `check [chemin]` | échoue sans réponse, ou avec une erreur 5xx |
| `logs`, `stop` | journal, arrêt |

## Limites

- La syntaxe des `Dockerfile` est celle de Docker : l'image est construite avec BuildKit.
- Ubuntu 24.04, un seul conteneur par machine. Il faut XBee 0.1.29 ou plus récent.
- Les images de base privées ne sont pas prises en charge.
- Les variables reçues sont enregistrées avec le conteneur, lisibles par `root` seulement.
- Sur les microVM QEMU de XBee, le conteneur partage le réseau de la machine et n'a pas
  de limites de ressources : le noyau n'offre pas ces fonctions.
