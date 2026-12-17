# Shadowgate Online 3.6

Usługa obsługuje wspólną listę pokoi, przesyłanie map, pozycje i wyniki wyścigu oraz równoczesną edycję. Zawiera wyłącznie kod serwera i definicje typów. Aby grać przez internet, właściciel wdraża tę paczkę raz. Pozostali gracze potrzebują tylko gry 3.6 i tego samego adresu HTTPS.

## Aktualizacja istniejącej usługi

Rozpakuj ZIP i umieść wszystkie dziewięć plików w katalogu głównym tego samego repozytorium na gałęzi main. Zastąp poprzednie wersje i zatwierdź zmiany. Sprawdź, czy obok server.py znajduje się room32.py. Zaczekaj na Live dla nowego commitu. W /health powinno pojawić się shadowgate-36. Adres gry pozostaje bez zmian. Protokół API 3.4 pozostaje wspólny. Wszyscy gracze powinni zaktualizować klienta do 3.6. Aktualizacja zamyka trwające sesje.

Wersja 3.6 synchronizuje strój i obsługuje dodatkowe aktualizacje ruchu przy dużym opóźnieniu. Nazwa modułu room32.py pozostaje bez zmian. Serwer przekazuje zmiany świata, trafienia i dane o ruchu. Część symulacji nadal wykonują klienci. Pokoje nie zapewniają zabezpieczeń turniejowych ani trwałego zapisu kampanii.

## Opcjonalny serwer dla Polski

Sprawdź region w panelu usługi. Jeśli obecna usługa działa poza Europą, możesz porównać opóźnienie z Frankfurtem. Po wysłaniu zawartości ZIP na GitHub wybierz Render → New → Blueprint i to samo repozytorium. Wpisz nową nazwę Blueprint. W polu Blueprint Path wpisz frankfurt.yaml. Sprawdź region Frankfurt oraz plan Free w podglądzie. W razie zajętej nazwy usługi zmień pole name tylko w frankfurt.yaml. Zatwierdź i poczekaj na Live.

Sprawdź /health na nowej usłudze. Wklej adres HTTPS bez /health w Graj → Multiplayer → pole adresu → Połącz / odśwież. Utwórz pokój i podaj ten sam adres innym graczom. Pokoje obu usług są osobne. Zmierz ping na tej samej mapie po rozgrzaniu obu usług. Wybierz serwer z niższym stabilnym opóźnieniem. Darmowe godziny są wspólne dla usług w jednym obszarze roboczym. Po teście możesz wstrzymać nieużywaną usługę.

## Pierwsze wdrożenie na Render

1. Rozpakuj ZIP. Umieść jego zawartość w głównym katalogu nowego repozytorium na GitHub. Pliki Dockerfile, room32.py, server.py, schema.py, types.json i render.yaml muszą leżeć obok siebie. Nie wysyłaj tam gry ani zapisów.
2. Wejdź na https://dashboard.render.com/ i połącz repozytorium przez New → Blueprint. Potwierdź wybraną usługę i sprawdź plan. Plik render.yaml wskazuje plan free. Jeśli nie jest dostępny na Twoim koncie, przed wyborem innego sprawdź opłaty. Alternatywnie wybierz New → Web Service, to repozytorium i środowisko Docker. Liczba instancji ma wynosić 1. Ścieżka kontroli stanu to /health.
3. Po wdrożeniu otwórz adres usługi z końcówką /health. Powinien pojawić się JSON z nazwą shadowgate-36. Gdy uśpiona usługa się uruchamia, poczekaj na ten wynik.
4. Skopiuj adres HTTPS bez /health. W grze wybierz Graj → Multiplayer. Wklej adres w górne pole i kliknij Połącz. Ten sam adres podaj pozostałym graczom. Nie wpisuj adresu panelu administracyjnego, adresu repozytorium ani klucza API.
5. Opcjonalnie wykonaj z komputera z Pythonem 3 polecenie python smoke.py https://ADRES-USLUGI. Test tworzy tymczasowy pokój z losowym hasłem, sprawdza jego widoczność, wejście drugiego klienta i przesłanie edycji, następnie opuszcza pokój. Nie wymaga instalacji gry.

Dokumentacja hostingu

- https://render.com/docs/web-services
- https://render.com/docs/blueprint-spec
- https://render.com/docs/free

## Inny hosting

Uruchom Dockerfile w usłudze kontenerowej z publicznym HTTPS. Serwer odczytuje PORT, domyślnie 8080. Przekazuj do niego POST /v1 i GET /health. Na własnym VPS z reverse proxy możesz zbudować obraz poleceniem docker build -t shadowgate34 . i uruchomić docker run -d --restart unless-stopped -p 127.0.0.1:8080:8080 shadowgate34. Skieruj publiczną domenę z TLS na port 8080 tego hosta przez reverse proxy. Nie wystawiaj portu HTTP bez TLS. Ustaw TRUST_PROXY=1 tylko za proxy, które ustawia lub dopisuje rzeczywisty adres klienta na końcu X-Forwarded-For. W przeciwnym razie pozostaw domyślne 0.

## Zasady działania

- Jeden proces Gunicorn z wieloma wątkami. Nie włączaj kilku replik ani wielu procesów roboczych. Katalog działa w pamięci, restart serwera zamyka pokoje. Po wdrożeniu nowej wersji wszyscy dołączają ponownie.
- Maksymalnie 100 pokoi, 8 osób w każdym. Po 35 sekundach bez odświeżenia klient wypada z pokoju przy kolejnym żądaniu. Pokój znika po odejściu ostatniej osoby. Nazwy pokoi i plansz oraz liczba uczestników są widoczne również dla pokoi na hasło. Używaj osobnego hasła do gry. Nie podawaj w nicku danych osobowych.
- Uczestnicy dostają treść mapy i mogą ją zachować. W edycji wszyscy mają takie same uprawnienia. Kopię zapisuj regularnie. Treści projektów publicznych nie są moderowane. Do pracy z zaufanymi znajomymi wybierz prywatny pokój.
- Gracze przesyłają stan postaci. Wyścig liczy czas od pierwszej synchronizacji gracza do zgłoszenia ukończenia. Rozgrywka ma charakter towarzyski. Serwer nie symuluje fizyki i nie weryfikuje prawdziwości wyniku.
- Limity rozmiaru dotyczą JSON przesyłanego przez /v1. Limit wynosi 22 000 000 bajtów na żądanie. Poziom ma maksymalnie 500 elementów. Klient wysyła osadzoną muzykę i tekstury z mapą. Wszystkie pokoje mają łącznie 96 MB na zakodowane multimedia. Pliki użytkowników nie są uruchamiane jako kod. Ochrona publicznej usługi przed nadużyciami wymaga też limitów po stronie hostingu.
