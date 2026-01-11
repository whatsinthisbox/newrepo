# Ściągawka poleceń Git

Ten plik zawiera listę kroków i poleceń potrzebnych do pracy z Git i GitHub.

---

## 1. Uwierzytelnianie (logowanie) do GitHub

Zanim zaczniesz wysyłać zmiany na GitHub, musisz się uwierzytelnić. Są dwie główne metody: **HTTPS z tokenem (prostsza)** i **SSH z kluczami (wygodniejsza i bezpieczniejsza)**.

### Metoda 1: HTTPS i Personal Access Token (PAT) - **Zalecana na początek**

Ta metoda jest prostsza w konfiguracji. Zamiast hasła do konta GitHub, używasz specjalnego tokena.

1.  **Wygeneruj token (PAT) na GitHubie:**
    *   Przejdź do ustawień na GitHubie: [Tokens (classic)](https://github.com/settings/tokens).
    *   Kliknij "Generate new token" -> "Generate new token (classic)".
    *   Nadaj tokenowi nazwę (np. "Mój Laptop"), ustaw datę ważności i zaznacz uprawnienia. Dla podstawowej pracy z repozytoriami wystarczy zaznaczyć `repo`.
    *   **Skopiuj token!** Po odświeżeniu strony już go nie zobaczysz. Zapisz go w bezpiecznym menedżerze haseł.

2.  **Użyj tokena:**
    *   Kiedy wykonasz polecenie `git push` lub `git clone` dla prywatnego repozytorium (używając URL-a `https://...`), Git poprosi Cię o login i hasło.
    *   **Login:** Twoja nazwa użytkownika na GitHub.
    *   **Hasło:** Wklej skopiowany **Personal Access Token (PAT)**.

Twój system (Windows, macOS) powinien zapamiętać token w pęku kluczy, więc nie będziesz musiał go wpisywać przy każdym `push`.

### Metoda 2: SSH - **Dla regularnej pracy**

Ta metoda wymaga jednorazowej konfiguracji, ale potem nie musisz wpisywać żadnych haseł ani tokenów. Działa na zasadzie pary kluczy: prywatnego (na Twoim komputerze) i publicznego (wgranego na GitHub).

**Krok 1: Generowanie kluczy SSH**
Sprawdź, czy masz już klucze. Wpisz `ls -a ~/.ssh`. Jeśli widzisz pliki `id_rsa` lub `id_ed25519`, przejdź do kroku 2. Jeśli nie:
```bash
# Wygeneruj nowy klucz (użyj swojego emaila)
ssh-keygen -t ed25519 -C "twoj-email@przyklad.com"

# Naciśnij Enter, aby zapisać w domyślnej lokalizacji.
# Możesz (i warto!) ustawić hasło (passphrase) do klucza. Będzie ono potrzebne tylko raz na sesję.
```

**Krok 2: Dodawanie klucza publicznego do GitHub**
```bash
# Skopiuj zawartość klucza publicznego do schowka
pbcopy < ~/.ssh/id_ed25519.pub
```
*   Przejdź do ustawień SSH na GitHub: [SSH and GPG keys](https://github.com/settings/keys).
*   Kliknij "New SSH key", wklej skopiowany klucz w pole "Key" i nadaj mu tytuł.

**Krok 3: Używanie `ssh-agent` (problem "eval agent")**
Twoje klucze są gotowe, ale jeśli ustawiłeś hasło (passphrase) dla klucza, system będzie o nie pytał przy każdym `git push`. To niewygodne. `ssh-agent` to program, który "zapamiętuje" Twoje hasło do klucza na czas trwania sesji w terminalu.

1.  **Start agenta w tle:** To właśnie robi ta "magiczna" komenda.
    ```bash
    eval "$(ssh-agent -s)"
    ```
    *   `ssh-agent -s`: Uruchamia agenta i zwraca komendy, które trzeba wykonać, aby terminal go "zobaczył".
    *   `eval "$(...)"`: Wykonuje te komendy. Bez `eval` nic by się nie stało.

2.  **Dodanie klucza do agenta:**
    ```bash
    # Dodaj swój prywatny klucz do agenta
    ssh-add ~/.ssh/id_ed25519
    ```
    *   Teraz zostaniesz poproszony o **hasło do klucza SSH (passphrase)**, które ustawiłeś podczas jego generowania.
    *   Po wpisaniu hasła agent je zapamięta. Od tej pory, dopóki nie zamkniesz terminala, wszystkie operacje `git` będą działać bez pytania o hasło czy token.

**Ważne:** Komendy `eval` i `ssh-add` trzeba zazwyczaj powtarzać w każdej nowej sesji terminala. Można to zautomatyzować, dodając je do pliku startowego Twojej powłoki (np. `.zshrc` lub `.bash_profile`), ale to już temat zaawansowany.

---

## 2. Tworzenie nowego repozytorium i wysyłanie pierwszego pliku

Poniższe kroki pokazują, jak zainicjować nowe repozytorium lokalnie, dodać plik i wysłać go do nowego repozytorium na GitHub.

1.  **Inicjalizacja lokalnego repozytorium Git:**
    Otwórz terminal w folderze projektu i wpisz:
    ```bash
    git init
    ```

2.  **Utworzenie i dodanie pierwszego pliku:**
    Utwórz plik (np. `README.md`) i dodaj go do poczekalni Git.
    ```bash
    # Utwórz plik z treścią
    echo "# Nazwa Mojego Projektu" >> README.md

    # Dodaj plik do poczekalni
    git add README.md
    ```

3.  **Zatwierdzenie zmian (commit):**
    Zapisz zmiany w historii repozytorium z komunikatem.
    ```bash
    git commit -m "Initial commit"
    ```

4.  **Połączenie z repozytorium na GitHub:**
    Najpierw utwórz puste repozytorium na swoim koncie GitHub. Następnie skopiuj jego URL i połącz je z lokalnym repozytorium. Pamiętaj, aby użyć odpowiedniego formatu URL:
    *   Dla metody **HTTPS**: `https://github.com/twoja-nazwa/nazwa-repo.git`
    *   Dla metody **SSH**: `git@github.com:twoja-nazwa/nazwa-repo.git`

    ```bash
    git remote add origin <URL-repozytorium-na-GitHub>
    ```

5.  **Wysłanie zmian na GitHub:**
    Wyślij swój pierwszy commit do zdalnego repozytorium.
    ```bash
    git push -u origin main
    ```

---

## 3. Dodawanie nowego pliku do istniejącego repozytorium

Gdy Twoje repozytorium jest już połączone z GitHub, poniższe kroki pokazują, jak dodać nowy plik i zaktualizować zdalne repozytorium.

1.  **Utworzenie nowego pliku:**
    Stwórz nowy plik w folderze projektu, np. `nowy_plik.txt`.
    ```bash
    touch nowy_plik.txt
    ```

2.  **Dodanie pliku do poczekalni:**
    ```bash
    git add nowy_plik.txt
    ```
    *Wskazówka:* Aby dodać wszystkie zmienione i nowe pliki, użyj: `git add .`

3.  **Zatwierdzenie zmian (commit):**
    ```bash
    git commit -m "Dodano nowy_plik.txt z wyjaśnieniem"
    ```

4.  **Wysłanie zmian na GitHub:**
    ```bash
    git push
    ```
