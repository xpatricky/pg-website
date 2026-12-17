# glosowitz.de – Azure Web App

Statische Seite aus reinem HTML und CSS. Kein Hugo, kein Build, keine externen Fonts oder Skripte.

## Inhalt

| Datei | Zweck |
|---|---|
| `index.html` | Die Seite |
| `index.html#impressum` | Impressum als Bereich unter der Visitenkarte (Adresse vor dem Veröffentlichen eintragen) |
| `styles.css` | Gestaltung (Farben oben in `:root`) |
| `favicon.svg` | Tab-Icon |
| `img/portrait.jpg` | Dein Porträt (Hochformat 4:5, ideal 640 × 800 px) |
| `web.config` | IIS-Konfiguration für App Service unter Windows: Startseite, Caching, Sicherheits-Header |

## Veröffentlichen (Azure CLI)

Im Ordner mit der `index.html`:

```bash
az login
az webapp up --name <app-name> --location germanywestcentral --html --sku F1
```

`--html` legt eine Windows-Web-App an, die statische Dateien direkt ausliefert. Ein erneuter Aufruf desselben Befehls aktualisiert die Seite.

Alternativ als ZIP in eine bestehende Web App:

```bash
zip -r site.zip . -x README.md
az webapp deploy --resource-group <rg> --name <app-name> --src-path site.zip --type zip
```

Wichtig: Die Dateien müssen direkt im ZIP liegen, nicht in einem Unterordner.

## Eigene Domain

Im Azure-Portal unter Web App → Benutzerdefinierte Domänen `glosowitz.de` und `www.glosowitz.de` hinzufügen, die angezeigten DNS-Einträge beim Domain-Anbieter setzen und ein kostenloses verwaltetes Zertifikat aktivieren. Hinweis: Für eigene Domains und SSL braucht die App mindestens den Tarif B1; F1 reicht nur für `*.azurewebsites.net`.

## Hinweise

- Kein Google-Fonts-Abruf: Die Seite nutzt die Systemschrift (San Francisco auf Apple-Geräten, sonst Helvetica/Arial). Das ist datenschutzfreundlich und schnell.
- Impressum: In `index.html` (Bereich Impressum) die Platzhalter `[Straße und Hausnummer]` und `[PLZ und Ort]` durch eine ladungsfähige Anschrift ersetzen.
