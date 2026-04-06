# Bartosz-stack

Deze Docker Compose stack bestaat uit:
- Adguard (DNS)
- Nginx Proxy Manager (reverse Proxy)
- Portainer (container manager)
- Vaultwarden (wachtwoord manager, is afhankelijk van HTTPS)
- Immich (foto app)

# Docker installeren
## Windows
https://docs.docker.com/desktop/setup/install/windows-install/
Download de Docker Desktop en installeren

## MacOS
https://docs.docker.com/desktop/setup/install/mac-install/

## Linux
https://docs.docker.com/desktop/setup/install/linux/

## Controleer dat de installatie gelukt is
Run command

```  
docker run hello-world  
```
# Extra voorbereiding
Maak twee docker netwerken aan:
```
docker network create frontend
docker network create backend
```

# Basic Bartosz Stack

## GIThub
Download de zip van de repository van mijn GITHUB.
https://github.com/wvdb9241/docker-workshop/

## Portainer
Portainer is een web-based GUI die er voor zorgt dat je overzichtelijk Docker containers, images, netwerken, en volumes kan bekijken en bewerken, zonder daarvoor naar de commandline te hoeven.

Start portainer:
```
docker compose up -d portainer
```

Open een browser en ga naar localhost:9100
Maak een gebruiker aan en log in.

## NGINX proxy manager
Dit is een reverse proxy. Dit zorgt ervoor dat je binnen je eigen netwerk niet meer op IP en Poort nummer hoeft te werken, maar dat je logische namen aan je services kan toekennen. Ook zorgt dit voor geldige certificaten bij HTTPS. Hiervoor is wel een domein vereist. Voor HTTP verkeer is dit niet nodig.

Start de service met
```
docker compose up -d adguard
```

Login met 
```
admin@example.com
changeme
```

Verander daarna gebruikersnaam en wachtwoord.

Voeg een nieuwe Proxy Host toe
Domeinnaam: portainer.wilco.brink-net.xyz
Scheme: http
IP: ip van de machine waarop de service draait
Poort: 9100 (portainer)

Nu is binnen Nginx bekend hoe de service heet. Hierna moet er nog een DNS zijn die de naam / url verder beschikbaar stelt.

## Adguard
Adguard is een DNS. Deze luistert op poort 53. Dit is een Domain Name Server en die zorgt ervoor dat de namen die in de browser balk ingetikt worden, vertaald worden naar IP addressen en weer terug. Zonder een DNS in het lokale netwerk doen de proxy hosts van Nginx niets.

Start de service
```
docker compose up -d adguard
```
Vervolgens is Adguard te bereiken op poort 3000.
Volg de wizard.
In principe hoeft hier niets aan veranderd te worden
Daarna is adguard bereikbaar op poort 82 (omdat nginx op poort 80 werkt) en niet meer op poort 3000

Voeg bij Filters -> DNS rewrites een wildcard domein toe.
Nu werken de urls die aan zijn gemaakt in Nginx.

Ook worden op deze manier het een en ander aan advertenties geblokkeerd, test dit met de pagina https://adblock.turtlecute.org/

Wanneer het belangrijker is om advertenties te blokkeren is pi-hole een goed alternatief voor AdguardHome, al kan AdguardHome dit ook.

## Vaultwarden
Vaultwarden is een self hosten wachtwoord manager die gebaseerd is op Bitwarden. Binnen de browser kan er dan ook gebruik gemaakt worden van de Bitwaren extentie, en ook voor de telefoon kan de bitwarden client gebruikt worden. Deze service kan alleen draaien via HTTPS. Dat betekend dat zonder geldige certificaten werkt de service niet. Hiervoor is het handig om een eigen domein te hebben.

Maak een API key aan die Zone lees rechten heeft en DNS edit rechten heeft. Dit kan bijvoorbeeld bij Cloudflare.
Stel bij Nginx voor Vaultwarden een DNS challenge in en geef de API key hieraan mee.


## Immich
Navigeer in een terminal naar de Immich folder.
Download de docker compose files:

```
wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O .env https://github.com/immich-app/immich/releases/latest/download/example.env
```

Pas de waarden in de env file aan waar nodig en verander de naam naar .env
Voeg de immich service toe aan de overkoepelende docker-compose.yaml die in de root van het project staat.
Start de container en doorloop de installatie op de juiste poort.
Probeer daarna ook om een synchronisatie uit te voeren met de telefoon.
