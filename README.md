# El Yazısı Metin Tanıma (HTR) için Derin Öğrenme Tabanlı Yöntemlerin Karşılaştırmalı Analizi

**Hazırlayan:** Emine GÖLÇÜK KUTLAR  
**Danışman:** Prof. Dr. Abdurrahim TOKTAŞ  
**Üniversite:** Ahmet Yesevi Üniversitesi — Yapay Zeka Yüksek Lisans Programı  
**Yıl:** 2026

---

## 📋 Proje Özeti

Bu çalışmada el yazısı metin tanıma (HTR) alanında üç farklı yöntem karşılaştırılmıştır:

| Model | CER (%) | WER (%) | Dizi Doğruluğu (%) |
|---|---|---|---|
| Baseline (HOG + LogReg) | 44,3 | 53,0 | 47,0 |
| CRNN (CNN + BiLSTM + CTC) | **16,7** | 54,6 | 46,0 |
| TrOCR (trocr-base-handwritten) | 141,3 | 257,3 | 4,4 |

---

## 📁 Dosya Yapısı

```
htr-comparison/
│
├── HTR_Karsilastirma.ipynb   # Ana Colab notebook (tüm adımlar)
├── README.md                  # Bu dosya
└── requirements.txt           # Gerekli kütüphaneler
```

---

## 🚀 Çalıştırma Talimatı

### 1. Google Colab'da Açma (Önerilen)

1. [Google Colab](https://colab.research.google.com) adresine git
2. `Dosya → GitHub'dan Notebook Aç` seçeneğiyle bu repoyu aç  
   **veya** `HTR_Karsilastirma.ipynb` dosyasını bilgisayarına indirip Colab'a yükle
3. Üst menüden `Çalışma Zamanı → Çalışma Zamanı Türünü Değiştir → T4 GPU` seç
4. Hücreleri sırayla çalıştır

### 2. Kaggle API Anahtarı

Notebook'u ilk çalıştırmadan önce:
- [kaggle.com](https://www.kaggle.com) → Ayarlar → API → **Create Legacy API Key**
- İndirilen `kaggle.json` dosyasını Colab'a yükle (Hücre 1 sizi yönlendirecek)

### 3. Adımlar

| Hücre Grubu | İçerik | Süre |
|---|---|---|
| Adım 1 | Veri indirme ve ön işleme | ~5 dk |
| Adım 2 | Baseline (HOG + LogReg) | ~2 dk |
| Adım 3 | CRNN eğitimi | ~5-10 dk |
| Adım 4 | TrOCR değerlendirmesi | ~10 dk |
| Adım 5 | Karşılaştırma + hata analizi | ~1 dk |

---

## ⚙️ Deney Kayıtları

| Parametre | Değer |
|---|---|
| Rassal Tohum (Seed) | 42 |
| Eğitim kümesi | 30 000 örnek |
| Doğrulama kümesi | 3 000 örnek |
| Test kümesi | 3 000 örnek |
| Görüntü boyutu | 32 × 128 px (gri tonlama) |
| Karakter sınıfı sayısı | 30 (29 karakter + CTC blank) |

### CRNN Hiperparametreleri

| Parametre | Değer |
|---|---|
| Epoch sayısı | 15 |
| Batch boyutu | 64 |
| Öğrenme oranı | 0,001 |
| Optimizasyon | Adam |
| LR Scheduler | StepLR (step=5, gamma=0,5) |
| Eğitim süresi | ~4,8 dakika |

### Baseline Hiperparametreleri

| Parametre | Değer |
|---|---|
| C (düzenleme) | 1,0 |
| max_iter | 1 000 |
| HOG: orientations | 9 |
| HOG: pixels_per_cell | (8, 8) |
| HOG: cells_per_block | (2, 2) |
| Eğitim süresi | ~23,1 saniye |

### TrOCR

| Parametre | Değer |
|---|---|
| Model | microsoft/trocr-base-handwritten |
| İnce ayar | Yok (doğrudan değerlendirme) |
| Çıkarım süresi | ~574 saniye (3 000 örnek) |

### Donanım

| Bileşen | Değer |
|---|---|
| Platform | Google Colab (ücretsiz) |
| GPU | NVIDIA Tesla T4 (16 GB VRAM) |
| İşletim sistemi | Ubuntu 22.04 |

---

## 📚 Gereksinimler

```
torch
torchvision
transformers
scikit-learn
scikit-image
opencv-python
jiwer
kaggle
matplotlib
numpy
pandas
Pillow
```

---

## 📊 Literatür Kıyası

| Yayın | Yöntem | Veri Seti | CER (%) | WER (%) |
|---|---|---|---|---|
| Kizilirmak ve ark. (2023) | CNN-BiLSTM+CTC | IAM (kelime) | 3,59 | 9,44 |
| Li ve ark. (2021) | TrOCR-Large | IAM (kelime) | 2,89 | — |
| Puigcerver (2017) | CNN+BiLSTM+CTC | IAM (satır) | 5,40 | 18,20 |
| **Bu çalışma — CRNN** | CNN+BiLSTM+CTC | Kaggle HWR (alt-küme) | **16,7** | **54,6** |

> **Not:** Literatürdeki çalışmalar IAM veri setinin tamamı üzerinde eğitilmiştir. Bu çalışmada Kaggle veri setinin 30 000 örneklik alt kümesi ve 15 epoch eğitim kullanılmıştır. Performans farkı mimari değil, veri ve compute kısıtından kaynaklanmaktadır.

---

## 📄 Lisans

Bu proje akademik amaçlı hazırlanmıştır. Veri seti [Kaggle Handwriting Recognition](https://www.kaggle.com/datasets/landlord/handwriting-recognition) (CC0 Lisansı) üzerinden erişilebilir.
