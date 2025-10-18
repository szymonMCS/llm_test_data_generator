# Generator Danych Testowych dla LLM

Proste narzędzie oparte na Google Colab i Gradio, które wykorzystuje model **Llama 3.2 3B-Instruct** do generowania syntetycznych danych testowych dla modeli językowych (LLM).

## 🚀 Przeznaczenie

Głównym celem tego narzędzia jest szybkie tworzenie zestawów danych do oceny i walidacji innych modeli LLM. Użytkownik może zdefiniować temat, typ testu (np. wielokrotnego wyboru, Q&A), format wyjściowy oraz liczbę rekordów, a model wygeneruje odpowiedni zestaw danych.

## ✨ Funkcjonalności

* **Interaktywny Interfejs:** Prosty interfejs użytkownika (UI) zbudowany przy użyciu **Gradio**.
* **Wydajny Model:** Wykorzystuje model `meta-llama/Llama-3.2-3B-Instruct` firmy Meta.
* **Oszczędność Zasobów:** Model jest ładowany w 4-bitowej kwantyzacji (`bitsandbytes`) , co pozwala na uruchomienie go w darmowej wersji Google Colab (np. na GPU T4).
* **Elastyczne Dane Wyjściowe:** Użytkownik może zdefiniować:
    * **Temat** (np. "Historia Polski")
    * **Typ testu** (Multiple Choice, Open-Ended, Q&A, Few-Shot, itp.)
    * **Format wyjściowy** (JSON, JSONL, CSV, YAML, TSV)
    * **Liczbę rekordów** (od 1 do 1000)
* **Integracja z Dyskiem Google:** Wygenerowane dane można zapisać jednym kliknięciem bezpośrednio w folderze `test_data` na Dysku Google użytkownika.

## ⚙️ Uruchomienie

Ten program jest zaprojektowany do uruchomienia jako notatnik Google Colab.

### Wymagania wstępne

1.  **Konto Google:** Potrzebne do uruchomienia Colab i zapisu na Dysku Google.
2.  **Token Hugging Face:** Model Llama 3.2 jest modelem chronionym. Musisz mieć token dostępu (read) ze swojego konta Hugging Face.

### Kroki uruchomienia

1.  **Otwórz w Google Colab:** Załaduj plik `.ipynb` do swojego środowiska Google Colab.
2.  **Ustaw Środowisko Uruchomieniowe:**
    * W menu wybierz `Środowisko wykonawcze` -> `Zmień typ środowiska wykonawczego`.
    * Upewnij się, że wybrany jest akcelerator sprzętowy **GPU** (np. T4).
3.  **Dodaj Sekret Hugging Face:**
    * W panelu po lewej stronie kliknij ikonę klucza (🔑 `Sekrety`).
    * Dodaj nowy sekret o nazwie `HF_TOKEN`.
    * Wklej swój token dostępu z Hugging Face jako wartość.
    * Upewnij się, że opcja "Dostęp notatnika" jest zaznaczona.
4.  **Uruchom Wszystkie Komórki:**
    * Wybierz `Środowisko wykonawcze` -> `Uruchom wszystko`.
    * **Autoryzacja Dysku Google:** Gdy pojawi się monit, zezwól notatnikowi na dostęp do Twojego Dysku Google.
    * **Autoryzacja Hugging Face:** Skrypt zaloguje się do Hugging Face przy użyciu zapisanego sekretu.
5.  **Użyj Interfejsu Gradio:**
    * Po zakończeniu ładowania modelu (może to potrwać kilka minut), na końcu notatnika pojawi się interfejs Gradio.
    * Wypełnij pola (Topic, Test Type, Format, Quantity) i kliknij **"Generate test data"**.
    * Aby zapisać wyniki, kliknij **"Save test data"**. Plik zostanie zapisany w `Moim Dysku/test_data/`.

## 🛠️ Główne Zależności

* `transformers` (do obsługi modelu i tokenizera)
* `accelerate`
* `bitsandbytes` (do kwantyzacji 4-bitowej)
* `torch`
* `gradio` (do budowy interfejsu użytkownika)