# Datenschutzerklärung

Stand: Mai 2026

## 1. Einleitung

Vielen Dank, dass Sie diese Anwendung („App“) nutzen. Wir legen großen Wert auf den Schutz Ihrer Privatsphäre. Diese Datenschutzerklärung erläutert, wie wir Ihre personenbezogenen Daten erfassen, verwenden, speichern und weitergeben, wenn Sie die App nutzen.

## 2. Welche Informationen wir erfassen

### 1) Spielleistungsdaten

- Abweichungszeit: Die Differenz zwischen dem Zeitpunkt, an dem Sie auf die Stopp-Taste tippen, und der Zielzeit (9,9 Sekunden) für jedes Spiel, mit vier Nachkommastellen in Sekunden, einschließlich positiver und negativer Werte.
- Spielzeitstempel: Der Zeitpunkt, zu dem jedes Spiel abgeschlossen wurde.
- Bewertungsinformationen: Bewertungen basierend auf Ihrer Abweichung (Perfect / Master / Expert / Good / Miss) und ob Sie die perfekte Abweichung getroffen haben (Perfect Hit).

### 2) Geräteinformationen

- Gerätetyp (iPhone): Wird zur Analyse der Leistung auf verschiedenen Gerätetypen verwendet.
- Betriebssystemversion (z. B. iOS 18.0): Wird für Kompatibilitätsanalysen und statistische Auswertungen verwendet.
- Eindeutiger Geräteidentifikator: Eine lokal gespeicherte, vom System automatisch erzeugte UUID, die verwendet wird, um dasselbe Gerät über verschiedene Spielsitzungen hinweg zu identifizieren. Sie wird nur hochgeladen, wenn das Hochladen von Punktzahlen aktiviert ist und Sie eine Punktzahl senden; dort dient sie zur Identifizierung Ihres Ranglisteneintrags und zur Durchsetzung des täglichen Übermittlungslimits.

### 3) Spitzname

- Spitzname: Standardmäßig wird ein Spitzname in der Form „Player_xxxx“ vergeben, den Sie jederzeit in den Einstellungen ändern können. Der Spitzname muss 1–12 Zeichen lang sein und darf nur Buchstaben, Zahlen, Unterstriche und Leerzeichen enthalten. Wenn das Hochladen von Punktzahlen aktiviert ist, wird Ihr Spitzname zusammen mit den Punktzahldaten an den Ranglistenserver übermittelt.

### 4) App-Einstellungen (nur lokal gespeichert)

- Status der Soundeffekte
- Status der haptischen Rückmeldung
- Spracheinstellung
- Datum des ersten Starts

Diese Einstellungen werden nur auf Ihrem Gerät gespeichert und nicht an Server übertragen.

## 3. Wie wir Ihre Informationen verwenden

1. Kernfunktionalität: Berechnung und Anzeige Ihrer Zeitabweichung und Bereitstellung von Spielbewertungsfeedback.
2. Lokale Datenspeicherung: Speichern Ihrer Spielhistorie auf Ihrem Gerät mit Core Data.
3. Ranglistenservice: Das Hochladen von Punktzahlen ist standardmäßig aktiviert, und Spielergebnisse (Abweichung, Bewertung, Spitzname, Gerätetyp, Systemversion) werden an den Cloud-Ranglistenserver übermittelt, damit Sie und andere sie einsehen können. Sie können dies jederzeit unter Einstellungen → Datenschutz & Daten deaktivieren; danach werden Ihre Punktzahlen nur auf Ihrem Gerät gespeichert.
4. Geräteidentifikation: Die lokale UUID dient als Kennung für Ihren Ranglisteneintrag und zur Durchsetzung des täglichen Übermittlungslimits.
5. Produktverbesserung: Analyse anonymisierter Statistiken zur Optimierung der Benutzererfahrung.

## 4. Audio-Funktionshinweis

Diese App nutzt die folgenden audiobezogenen Technologien:

| Technologie | Zweck | Mikrofonberechtigung erforderlich |
| --- | --- | --- |
| AVAudioSession | Konfiguration der Audio-Session und gemeinsame Nutzung mit anderen Audio-Apps (Mix-Modus) | Nein |
| AVAudioEngine / AVAudioPlayerNode | Wiedergabe von Soundeffekten in der App (Countdown, Herzschlag, Stopp, Perfect Hit, Fehlermeldungen) | Nein |
| CoreHaptics | Bereitstellung von haptischem Feedback (Vibration) | Nein |

Wichtiger Hinweis: Diese App verwendet kein Mikrofon und erfasst keine Audioeingabedaten. Alle Töne werden aus Sounddateien innerhalb der App abgespielt, und es ist keine Mikrofonberechtigung erforderlich.

Gemäß der App-Store-Berechtigungserklärung ist die von dieser App deklarierte Audio-Berechtigung auf das Management der System-Audio-Session begrenzt und beinhaltet keine Mikrofonerfassung. Die App spielt nur integrierte Soundeffekte ab und greift nicht auf die Audioeingabe des Benutzers zu oder zeichnet sie auf.

## 5. Informationenaustausch und Offenlegung

Wir verkaufen, vermieten oder teilen Ihre personenbezogenen Daten nicht mit Dritten.

Die einzige Ausnahme ist das Hochladen von Punktzahlen: Wenn das Hochladen aktiviert ist, werden Ihre Spieldaten an unseren Cloud-Server (Supabase) übertragen. Sie können das Hochladen jederzeit unter Einstellungen → Datenschutz & Daten deaktivieren. Der Serveranbieter erfüllt die geltenden Datenschutzbestimmungen, und wir haben angemessene Maßnahmen ergriffen, um die Sicherheit Ihrer Daten zu gewährleisten.

## 6. Datenspeicherung und Aufbewahrung

- Lokale Daten: Ihre Spielhistorie wird auf Ihrem Gerät gespeichert und bleibt erhalten, bis Sie den Verlauf in der App löschen oder die Anzahl der lokalen Einträge 1.000 überschreitet.
- Cloud-Daten: Ranglistenpunkte werden auf dem Supabase-Server gespeichert und bleiben erhalten, bis Sie Ihren Verlauf löschen oder wir sie im laufenden Betrieb löschen. Sie werden nicht nach einem täglichen Übermittlungskontingent aufbewahrt.
- Datenbereinigung: Wenn die Anzahl der lokalen Einträge 1.000 überschreitet, entfernt das System automatisch die ältesten Einträge, um Speicherplatz freizugeben.

## 7. Ihre Rechte

Nach geltendem Datenschutzrecht haben Sie folgende Rechte:

1. Auskunftsrecht: Sie können Ihre in der App erzeugten personenbezogenen Daten jederzeit einsehen.
2. Recht auf Berichtigung: Korrektur unrichtiger Informationen (z. B. Spitzname).
3. Recht auf Löschung: Sie können Ihre lokalen und serverseitigen Punktzahldatensätze direkt in der App unter Einstellungen → Datenschutz & Daten → Verlauf löschen entfernen oder uns bitten, sie zu löschen.
4. Widerrufsrecht: Sie können das Hochladen von Punktzahlen jederzeit unter Einstellungen → Datenschutz & Daten deaktivieren. Ihre Punktzahlen werden dann nur auf Ihrem Gerät gespeichert, was die weitere Nutzung der Kernfunktionen der App nicht beeinträchtigt.
5. Widerspruchsrecht: Wenn Sie der Ansicht sind, dass wir personenbezogene Daten in unangemessener Weise verarbeiten, können Sie Widerspruch einlegen.

Um diese Rechte auszuüben, kontaktieren Sie uns bitte unter yufei.cjn@outlook.com.

## 8. Datensicherheit

Wir treffen angemessene technische und organisatorische Maßnahmen zum Schutz Ihrer personenbezogenen Daten, unter anderem:

- Verwendung von HTTPS zur Verschlüsselung aller Netzübertragungen
- Implementierung von Zeilenebenen-Sicherheit (RLS) auf dem Server, um den Datenzugriff zu begrenzen
- Vertrauen auf den iOS-Gerätedatenschutz (z. B. Gerätecode und systemweite Verschlüsselung) für lokale Daten; die App nimmt keine zusätzliche Verschlüsselung auf Anwendungsebene vor

Wir können jedoch keine absolute Sicherheit für Internetübertragungen garantieren. Bitte bewahren Sie Ihre persönlichen Informationen sorgfältig auf.

## 9. Schutz von Minderjährigen

Diese App richtet sich an Nutzer aller Altersgruppen. Für minderjährige Nutzer empfehlen wir die Nutzung unter Aufsicht eines Erziehungsberechtigten. Wir erfassen nicht absichtlich personenbezogene Daten von Minderjährigen. Wenn wir feststellen, dass ohne Zustimmung der Erziehungsberechtigten personenbezogene Daten von Minderjährigen erfasst wurden, werden wir diese so schnell wie möglich löschen.

## 10. Aktualisierung der Richtlinie

Wir können diese Datenschutzerklärung von Zeit zu Zeit aktualisieren. Aktualisierte Richtlinien werden in der App angekündigt oder auf andere geeignete Weise mitgeteilt. Wir empfehlen Ihnen, diese Richtlinie regelmäßig zu prüfen, um zu verstehen, wie wir Ihre Informationen schützen.

## 11. Kontakt

Wenn Sie Fragen, Anregungen oder Vorschläge zu dieser Datenschutzerklärung haben oder Ihre Datenschutzrechte ausüben möchten, kontaktieren Sie uns bitte über:

- E-Mail: yufei.cjn@outlook.com

Wir werden nach Eingang Ihrer Anfrage so schnell wie möglich antworten.

---

Diese Datenschutzerklärung tritt mit dem Datum der Veröffentlichung in Kraft. Vielen Dank für Ihr Vertrauen und Ihre Unterstützung.

---

# Nutzungsbedingungen und Verhaltensregeln

Stand: Oktober 2026

Diese Nutzungsbedingungen regeln Ihre Nutzung dieser App, einschließlich der Funktionen für nutzergenerierte Inhalte. Durch die Nutzung der App und der weltweiten Bestenliste stimmen Sie diesen Bedingungen zu.

## 1. Nutzergenerierte Inhalte (Spitznamen)

Der einzige nutzergenerierte Inhalt in dieser App ist der öffentliche Spitzname, der in der weltweiten Bestenliste angezeigt wird. Standardmäßig wird automatisch ein Spitzname in der Form „Player_xxxx“ vergeben, der in den Einstellungen geändert werden kann.

Sie verpflichten sich, keinen Spitznamen zu verwenden, der Folgendes enthält:

- Belästigung, Bedrohung, Beleidigung oder persönliche Angriffe
- Hassrede, Rassismus, Sexismus oder jegliche Form von Diskriminierung
- Sexuelle, obszöne, pornografische oder gewalttätige Inhalte
- Schimpfwörter oder vulgäre Ausdrücke
- Spam, Werbung, kommerzielle Werbung, URLs, E-Mail-Adressen oder Kontaktdaten
- Identitätsnachahmung einer anderen Person oder Organisation
- Jegliche illegalen oder die Rechte Dritter verletzenden Inhalte

Der Spitzname muss 1–12 Zeichen lang sein und darf nur Buchstaben, Zahlen, Unterstriche und Leerzeichen enthalten.

## 2. Automatische Inhaltsfilterung

Alle Spitznamen werden sowohl in der App als auch auf dem Server anhand von Zeichenregeln und einer mehrsprachigen Liste anstößiger Wörter geprüft. Nicht konforme Spitznamen werden abgelehnt und niemals in der Bestenliste angezeigt.

## 3. Melden anstößiger Inhalte

Wenn Sie einen anstößigen Spitznamen in der Bestenliste sehen:

1. Halten Sie die Zeile des Spielers gedrückt (Ihre eigene Zeile können Sie nicht melden).
2. Tippen Sie auf „Spieler melden“ und wählen Sie einen Grund (Beleidigung oder Belästigung, Spam oder Werbung, sexuelle Inhalte, Hass oder Diskriminierung, sonstiges).

Meldungen sind auf 20 pro Gerät pro Tag begrenzt und doppelte Meldungen werden zusammengeführt. Wir prüfen jede Meldung und können anstößige Inhalte und Spieler entfernen. Sie können uns auch unter yufei.cjn@outlook.com kontaktieren.

## 4. Spieler blockieren

Halten Sie eine Zeile der Bestenliste gedrückt und tippen Sie auf „Spieler blockieren“, um den Spieler auf diesem Gerät auszublenden. Die Blockierung gilt nur auf diesem Gerät und kann jederzeit aufgehoben werden.

## 5. Durchsetzung

Wir können nach eigenem Ermessen und ohne vorherige Ankündigung Spitznamen ablehnen, Bestenlisten-Einträge löschen oder Spieler, die gegen diese Bedingungen verstoßen, vorübergehend oder dauerhaft sperren. Gesperrte Spieler können keine Punkte einreichen, und ihre vorhandenen Einträge werden aus allen Bestenlisten ausgeschlossen.

## 6. Hinweis zu Drittanbietern (Apple)

Diese App enthält nutzergenerierte Inhalte. Apple übernimmt keine Verpflichtung oder Haftung in Bezug auf diese nutzergenerierten Inhalte. Bei Meinungsverschiedenheiten oder Bedenken bezüglich nutzergenerierter Inhalte können Sie Apple unter https://www.apple.com/legal/internet-services/itunes/ kontaktieren.

## 7. Kontakt

Bei Fragen zu diesen Bedingungen oder Moderationsentscheidungen kontaktieren Sie uns unter yufei.cjn@outlook.com.

Diese Bedingungen treten mit dem Datum der Veröffentlichung in Kraft.
