# tbstat-dashboard

Öffentliches Dashboard "TB-Statistik" des Tuberkulose-Zentrums Hamburg: interaktive Kurzfassung mit freigegebenen, aggregierten Jahreswerten.

- Datei: `tb-dashboard.html` (Single-File-HTML, ohne Passwort)
- Die passwortgeschützte Fassung liegt im Repository `tbstat-portal`.

Die Version steht im Fußbereich der Seite und als Git-Tag `vX.Y`. Jede Änderung erhält einen Changelog-Eintrag und eine Commit-Nachricht `Dashboard vX.Y: …`.

## Changelog

- v1.0 (31.10.2026): Erste Fassung mit Hamburg-Design (Arial), GoatCounter-Zähler und Link "Informationsseiten des Tuberkulosezentrums".
- v1.1 (31.10.2026): `index.html` als Weiterleitung auf `tb-statistik.html` ergänzt, damit GitHub Pages im Hauptverzeichnis das Dashboard öffnet.
- v1.2 (03.11.2026): Neue Abschnitte "Betroffenes Organ" (Lunge gegenüber außerhalb der Lunge, Formen der extrapulmonalen Tuberkulose; 2017–2025 und 2025) und "Infektiosität der Lungentuberkulose" (mikroskopisch offen, kulturell offen, geschlossen; 2019–2025) mit Zusatztabelle.
- v1.3 (03.11.2026): Abschnitt "Geburtsland" (In Deutschland gegenüber im Ausland geboren, häufige Geburtsländer) vollständig entfernt, ebenso die Kennzahl "im Ausland geboren" und die Tabellenspalte. "Alter" und "Medianalter" stehen jetzt als zwei getrennte Karten nebeneinander.
- v1.4 (04.11.2026): Hinweise zu den Zahlen ergänzt um die Erklärung zu Abweichungen gegenüber den RKI-Zahlen (unterschiedliche Stichtage, RKI-Stichtag 28.02. des Folgejahres). Formulierung zu kleinen Fallzahlen überarbeitet.
- v1.5 (04.11.2026): Datenstand Juli 2026 in den Hinweisen zu den Zahlen genannt.
- v1.6 (14.11.2026): Versionsnummer im Fußbereich der Seite angezeigt. Git-Tags eingeführt (ab `v1.6`).
- v1.7 (14.11.2026): Seite von `tb-statistik.html` in `tb-dashboard.html` umbenannt. `tb-statistik.html` bleibt als Weiterleitung bestehen, damit alte Links weiter funktionieren. `index.html` verweist auf die neue Datei.
- v1.8 (03.12.2026): Datengrundlage vollständig auf die Excel `Statistik_ab_2017_neu_2_1_updated_anonym.xlsx` umgestellt und alle Kennzahlen neu berechnet. Abschnitt "Geburtsland" wiederhergestellt (Karten "Geburtsland" und "Häufige Geburtsländer", Kennzahl "im Ausland geboren", Tabellenspalte). Geänderte Werte: Geburtsland (in Deutschland geboren und die fünf Länder), Altersgruppen (jetzt alle 1.726 Fälle mit Alter), Medianalter 2019 und 2025 (38,5 statt 39), Infektiosität 2025 (kulturell offen 63 statt 64), Betroffenes Organ (2018–2025, Sonstige 25 statt 29), Anlass der Diagnose (2018–2025 statt 2017–2024, neu aus den Einzelfällen berechnet; § 36 ohne JVA, JVA unter "Sonstiger Anlass"). Unverändert: Fallzahlen, Inzidenz (Bevölkerungszahlen des Statistischen Amts), Kinder unter 15, MDR/XDR, Behandlungsergebnisse. Angeglichen an die bereinigte Excel: Inzidenz 2022 (8,5) und 2023 (11,1) mit den amtlichen Jahresbevölkerungen, Infektiosität (kulturell offen) 2020 und 2022 um je einen Fall korrigiert (doppelt markierte Fälle zählen nur als mikroskopisch offen).
- v1.9 (04.12.2026): Anlass der Diagnose: Aufnahme in eine Justizvollzugsanstalt (JVA) zählt jetzt zur Reihenuntersuchung nach § 36 IfSG statt zu „Sonstiger Anlass“ (2018–2025 neu berechnet, Anmerkung der Karte angepasst). Alle übrigen Kennzahlen unverändert.
- v1.10 (04.12.2026): Hauptorgan nach Klärung in der Akte bei zwei Fällen auf Lunge korrigiert (150/A/2021 von Lymphknoten extrathorakal, 045/M/2025 von Pleura): Lunge 2018–2025 jetzt 1.149 Fälle (77,4 %), 2025 jetzt 153 Fälle. Alle übrigen Kennzahlen unverändert.
- v1.11 (04.12.2026): Nach Klärung in der Akte ist 080/M/2022 in Deutschland geboren (vorher Afghanistan): Deutschland 2022 jetzt 24 Fälle, Afghanistan 2022 jetzt 25. Alle übrigen Kennzahlen unverändert.
- v1.12 (04.12.2026): Infektiosität der Lungentuberkulose 2019–2022 nach Nacherfassung der Akten neu berechnet (2019: mikroskopisch 72, kulturell 60, geschlossen 20; 2020: geschlossen 9; 2022: kulturell 47). Hauptorgan: Pleura 62 (007/M/2019), 2025: Lunge 154 (192/A/2025), Basis 1.483 bzw. 191. Geburtsland 2018: 199/M/2018 Russische Föderation ergänzt (Basis 179).
- v1.13 (05.12.2026): Infektiosität der Lungentuberkulose: Hinweis für 2017 und 2018 geändert in „Für 2017 und 2018 ist die Auswertung der Infektiosität nicht vorgenommen worden.“ (Untertitel, Anzeige bei Auswahl des Jahres, Hinweise zu den Zahlen). Zahlen unverändert.
- v1.14 (05.12.2026): Anlass der Diagnose: Hinweis ergänzt, dass die Auswertung für 2017 noch nicht vorgenommen worden ist (Untertitel der Karte und Hinweise zu den Zahlen). Zahlen unverändert.
- v1.15 (05.12.2026): Infektiosität der Lungentuberkulose: Hinweis zu 2017 und 2018 um das Wort „noch“ ergänzt („… noch nicht vorgenommen worden“). Zahlen unverändert.
