# BalconyCapybara

[Kapibary na balkonie](https://tomaszjader.github.io/balcony-capybara/) · [English](https://tomaszjader.github.io/balcony-capybara/en/) · [简体中文](https://tomaszjader.github.io/balcony-capybara/zh/)

Kapi i Bara robią sobie przerwę na siódmym piętrze. To fikcyjna historia z balkonowej serii BalconyFarm, BalconyCow, BalconyPig i BalconyCat.

## Jak działa strona

- Przewijanie steruje wyciszonym filmem w obie strony. „Posłuchaj” odtwarza go z dźwiękiem. Przy włączonym ograniczeniu ruchu film jest pobierany dopiero na żądanie.
- Kalkulator mnoży liczbę przerw dziennie przez czas jednej przerwy i liczbę dni. Domyślne trzy przerwy po pięć minut dają w tydzień godzinę i 45 minut.
- Minutnik odlicza jedną przerwę. Można go zatrzymać, wznowić lub uruchomić od nowa. Zmiana długości przerwy ustawia go od nowa. Koniec odliczania sygnalizuje komunikat na stronie. Przeładowanie strony lub zmiana języka kończy sesję.
- Formularz lokalnie przygotowuje treść do skopiowania lub otwarcia w aplikacji pocztowej. Wiadomość wysyła użytkownik. Adres odbiorcy jest w plikach HTML i app.js.
- Film i zdjęcia z Higgsfielda są w katalogu assets. Kroje DM Sans i Fraunces wraz z licencjami SIL Open Font License są w katalogu fonts.

## Uruchomienie

Uruchom `python3 -m http.server 8000` w katalogu głównym i otwórz http://localhost:8000/. Strona nie wymaga kompilacji, kluczy API ani instalowania pakietów.

GitHub Pages publikuje katalog główny gałęzi `main`. Polska strona jest w katalogu głównym, angielska w `en/`, a chińska uproszczona w `zh/`. Wersje współdzielą style.css i app.js. Przy zmianach treści zachowaj wspólne identyfikatory sekcji we wszystkich trzech plikach HTML.
