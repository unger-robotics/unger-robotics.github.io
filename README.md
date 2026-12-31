# Weiterleitungen zur AMR-Dokumentation

Die [AMR-Dokumentation](https://unger-robotics.github.io/amr-autonomy-lab/)
gehört zum Repository [amr-autonomy-lab](https://github.com/unger-robotics/amr-autonomy-lab).
Bis zum 26. Dezember 2026 hieß es `amr-projekt`. Diesen früheren
Repository-Namen freihalten, damit GitHub alte Repository-Links weiterleitet.

Die [Startadresse](https://unger-robotics.github.io/) führt zur AMR-Dokumentation.
Die [robots.txt](https://unger-robotics.github.io/robots.txt) im Stammverzeichnis
verweist auf die Sitemap der Dokumentation.

## Alte Lesezeichen erhalten

GitHub Pages veröffentlicht den Inhalt von `main` aus dem Stammverzeichnis.
Für jeden der 35 bisherigen Pfade unter `amr-projekt/` gibt es eine
`index.html`. Die Seiten verweisen direkt auf das jeweilige Ziel unter
`/amr-autonomy-lab/`. JavaScript übernimmt Suchparameter und Sprungmarke.
Ohne JavaScript greift die HTML-Weiterleitung mit null Sekunden Wartezeit.
Der kanonische Link und der anklickbare Ersatzlink zeigen auf dieselbe Zielseite.

Bei einer weiteren Umbenennung alle Ziele in der betroffenen Datei zusammen
aktualisieren. Eine Stichprobe mit und ohne JavaScript ist die
[alte Seite zur Navigation](https://unger-robotics.github.io/amr-projekt/ros2/navigation/).
Sie führt zur [neuen Seite](https://unger-robotics.github.io/amr-autonomy-lab/ros2/navigation/).

## Google Search Console

Die Bestätigungsdatei und die bisherige Property für den Verlauf behalten.
Die [aktive Sitemap](https://unger-robotics.github.io/amr-autonomy-lab/sitemap.xml)
gehört zur neuen Property. Sie enthält beim Umzug 30 URLs.
Auch die fünf Seiten mit `noindex` bleiben über alte Lesezeichen erreichbar.
[Prüfanleitung im Projekt](https://github.com/unger-robotics/amr-autonomy-lab/blob/main/docs/seo-setup-checklist.md)

## Nutzungsrechte

Für die Weiterleitungen gilt MIT, für eigene Erläuterungen CC BY 4.0. Die Google-Verifizierung ist ausgenommen.

[Lizenz](LICENSE) · [Nutzungsrechte](docs/nutzungsrechte.md) · [Drittlizenzen und KI-Mitwirkung](DRITTLIZENZEN.md)
