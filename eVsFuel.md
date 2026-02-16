# eVsFuel Projekt – Vollständige Anforderung (Stand: 2026-02-13)

Baue eine Progressive-Web-App mit dem Namen: „eVsFuel“.

Mit der App sollen detailliert die Kosten von verschiedenen Fahrzeugen – speziell Elektroautos mit Verbrenner (Diesel/Benzin) – im Laufe der Nutzungsdauer verglichen werden. Die App (PWA) ist Mobile First – soll aber auch auf Desktop gut aussehen und funktionieren.

**Technik:**
- HTML/JS/CSS – möglichst in einer Datei
- Externe Ressourcen/Tools (JS Frameworks, Bilder etc.) dürfen genutzt werden
- Gängige Favicons/Icons/App-Icons enthalten (Platzhalter)
- Die App ist auf Deutsch (UI, Formate, Dezimaltrennzeichen, EUR usw.)

**Layout:**
- Modernes, aufgeräumtes, zeitgemäßes Design
- Ganz oben: Header-Zeile mit App-Namen und Burger-Menü (links) für Einstellungen, Infos und Zusatzfunktionen
- Oberes Drittel: Interaktives, dynamisches Vergleichsdiagramm / Info-Display
- Darunter: Allgemeine Werte direkt einstellbar (jährliche Laufleistung, Haltedauer – Slider/Stepper)
- Zwei Tabs (Buttons unten) je Fahrzeugdaten; mehr Tabs (+/- Symbol), min. 2, max. 5 Fahrzeuge; vordefinierte Fahrzeugmodelle wählbar
- Werte können individuell angepasst und zurückgesetzt werden; möglichst Slider/Stepper statt Freitext
- Eingabebereich ist dynamisch in der Höhe und scrollbar, restliche Elemente immer sichtbar
- Sinnvolle Bezeichnungen und Info-Buttons neben Einstellungen (Tooltips/Popovers)

**Features & Funktionen:**
- Fahrzeugdaten (10 gängige Modelle pro Kategorie, flexibel erweiterbar, im Code/JSON)
- Einstellbare Fahrzeugwerte: Bezeichnung, Anschaffungskosten, laufende Kosten (jährl. Versicherung, Steuer, Verbrauch, Wartung, Wertverlust-Regler, Restwert-Anzeige), E-spez. Daten (Batteriekapazität, Zellchemie, Förderung, ...), für PHEV zusätzlich Verbrennerdaten
- Bereiche/Steps der Slider/Stepper sinnhaft gewählt
- Wertverlust: nicht linear, von Alter und Laufzeit abhängig; Restwert-Kalkulation angezeigt

**Menü-Funktionen:**
- Kraftstoffkosten-Schieber mit Preisbereichen/Hinweisen (kWh, Benzin, Diesel)
- Förderung, Kostenmodi-Auswahl (laufend/gesamt, mit/ohne Wertverlust)
- Speicherung: Aktuelle Sets (Datenstände) im localStorage, max. 20, benennbar/löschbar
- Export/Teilen per URL (Parameter); Hinweis, wenn zu lang; Seiten-Titel/Description passen sich Inhalt an
- Über diese App: Bereich mit editierbarem Beschreibungstext

**Diagramm & Info-Display:**
- Hauptdiagramm TCO (Total Cost of Ownership) je Fahrzeug im Zeitverlauf, farbcodiert
- CO2-Bilanz als Wert (Text)
- Anzeige passt sich in Echtzeit an Einstellungen an
- Button „Detailansicht“: Vollbild-Diagramm mit allen Kostendetails, zusätzl. Balkendiagramm für Kostenzusammensetzung, Druckfunktion

Alle Details siehe Original-Prompt und Gesprächsverlauf.

_Stand: vollständige Detailanforderung aus User-Prompt, 2026-02-13_