Sobald die Community mit Auth-Plugin installiert ist, prüft REDAXO bei jedem Seitenaufruf ob eine Communityaktion gewünscht ist. Es gibt fest definierte Felder mit denen man sich einloggen kann.

Um sich einzuloggen muss ein Formular erstellt werden, welches diese Feldnamen hat (rex_com_auth_name, rex_com_auth_psw). Werden diese übergeben (als einfach abgeschickt und an irgendeinen Artikel geschickt) wird automatisch eine Authentifizierung durchgeführt und auf die entsprechenden Artikel verwiesen. Zusätzlich muss der User mindestens auf status=1 stehen, damit ein erfolgreicher Login möglich ist. Diese XForm-Formularklassen helfen bei der Erstellung dieser Formulare.

Will man sich nun wieder ausloggen, kann jeder Link verwendet werden, welcher auf einen REDAXO-Artikel verweist und man den Parameter und Wert ?rex_com_auth_logout=1 mitgibt.

Über die verschiedenen Artikelzuweisungen werden die entsprechenden Weiterleitungen definiert:

* Sprung zu diesem Artikel wenn erfolgreich eingeloggt
* Sprung zu diesem Artikel wenn nicht erfolgreich eingeloggt
* Sprung zu diesem Artikel nach dem Ausloggen
* Sprung zu diesem Artikel wenn auf gesperrtem Artikel zugriffen wird 

Ist man erfolgreich eingeloggt, hat man über PHP das Object $REX['COM_USER'] zur Verfügung. Über $REX['COM_USER']->getValue('name'), wie 'id' etc, kann man die Werte eines Users auslesen. Ist man nicht eingeloggt, dann ist das $REX['COM_USER']-Objekt nicht gesetzt. 
