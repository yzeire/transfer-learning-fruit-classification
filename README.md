# 🍎🍌🍊 Transfer Learning ile Görüntü Sınıflandırma

## 1. Proje Hakkında

Bu projede, Transfer Learning yöntemi kullanılarak görüntülerden meyve sınıflandırması yapan bir derin öğrenme modeli geliştirilmiştir.

Uygulamanın amacı, verilen bir meyve görüntüsünün elma, muz veya portakal olduğunu otomatik olarak tahmin etmektir.

Proje Python ve TensorFlow kullanılarak Google Colab ortamında gerçekleştirilmiştir.

## 2. Seçilen Problem

Proje kapsamında üç farklı meyve türünün görüntüler üzerinden sınıflandırılması problemi seçilmiştir.

Modelin sınıflandıracağı kategoriler:

- Elma
- Muz
- Portakal

Model, görüntüleri analiz ederek hangi meyve sınıfına ait olduklarını tahmin etmektedir.

## 3. Kullanılan Veri Seti

Projede Kaggle platformunda bulunan **Fruits-360** veri seti kullanılmıştır.

**Veri seti bağlantısı:**  
https://www.kaggle.com/datasets/moltean/fruits

Veri setindeki farklı meyve çeşitleri üç ana sınıfta birleştirilmiştir: Elma, Muz ve Portakal.

Veri seti eğitim, doğrulama ve test olarak ayrılmıştır.

| Veri türü | Görüntü sayısı |
|---|---:|
| Eğitim | 5.139 |
| Doğrulama | 1.284 |
| Test | 2.157 |
| **Toplam** | **8.580** |

Her sınıfın eğitim ve test verilerinde eşit sayıda görüntü bulunması sağlanmıştır.

## 4. Kullanılan Hazır Model

Projede önceden eğitilmiş **MobileNetV2** modeli kullanılmıştır.

MobileNetV2, ImageNet veri seti üzerinde önceden eğitilmiş bir evrişimsel sinir ağı modelidir.

Modelin mevcut öğrenilmiş katmanları korunmuş ve yeni veri setimize uygun üç sınıflı sınıflandırma katmanları eklenmiştir.

Bu işlem Transfer Learning yöntemiyle gerçekleştirilmiştir.

### Neden MobileNetV2?

- Önceden eğitilmiş bir model olması.
- Görüntü sınıflandırma görevlerinde kullanılabilmesi.
- Görece hafif ve hızlı bir mimariye sahip olması.
- Transfer Learning uygulamak için uygun olması.

## 5. Modelin Eğitim Süreci ve Başarı Sonuçları

Model 10 epoch boyunca eğitilmiştir.

Eğitim sırasında doğruluk (Accuracy) ve kayıp (Loss) değerleri takip edilmiştir.

Elde edilen sonuçlar:

| Performans ölçütü | Sonuç |
|---|---:|
| Eğitim doğruluğu | %99,98 |
| Doğrulama doğruluğu | %99,84 |
| Test doğruluğu | %99,86 |
| Test kaybı | 0.0029 |

Model, daha önce eğitim sırasında kullanılmamış 2.157 test görüntüsü üzerinde değerlendirilmiştir.

Test sonucunda 2.154 görüntü doğru, 3 görüntü yanlış sınıflandırılmıştır.

## 6. Doğru ve Yanlış Tahmin Örnekleri

Modelin test veri setinden seçilen beş örnek üzerindeki tahminleri incelenmiştir.

| Gerçek sınıf | Tahmin | Sonuç |
|---|---|---|
| Elma | Elma | Doğru |
| Muz | Muz | Doğru |
| Portakal | Portakal | Doğru |
| Muz | Muz | Doğru |
| Portakal | Elma | Yanlış |

Modelin yaptığı yanlış tahminlerde portakal görüntülerini elma olarak sınıflandırdığı görülmüştür.

Karışıklık matrisi incelendiğinde:
- 719 elma doğru sınıflandırılmıştır.
- 719 muz doğru sınıflandırılmıştır.
- 716 portakal doğru sınıflandırılmıştır.
- 3 portakal elma olarak tahmin edilmiştir.

## 7. Uygulama Nasıl Geliştirilebilir?

Proje aşağıdaki çalışmalarla geliştirilebilir:

- Daha fazla meyve sınıfı eklenebilir.
- Farklı ışık ve arka plan koşullarında çekilmiş görüntüler kullanılabilir.
- Veri setindeki görüntü çeşitliliği artırılabilir.
- Farklı hazır modellerle performans karşılaştırması yapılabilir.
- Model, kullanıcıların kendi görüntülerini yükleyerek tahmin yapabileceği bir arayüze dönüştürülebilir.

## 8. Kullanılan Teknolojiler

- Python
- TensorFlow
- Keras
- MobileNetV2
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn
- Google Colab

## 9. Sonuç

Bu proje kapsamında Transfer Learning yöntemi kullanılarak üç farklı meyve türünü sınıflandırabilen bir görüntü sınıflandırma modeli geliştirilmiştir.

MobileNetV2 modeli kullanılarak gerçekleştirilen eğitim sonucunda test veri setinde %99,86 doğruluk elde edilmiştir.

Sonuçlar, Transfer Learning yönteminin görüntü sınıflandırma problemlerinde başarılı şekilde uygulanabileceğini göstermektedir.

## 📊 Model Sonuçları

### Eğitim Başarısı
![Accuracy](indir.png)

### Eğitim Kaybı
![Loss](indir%20(1).png)

### Karışıklık Matrisi
![Confusion Matrix](indir%20(2).png)

### Tahmin Örnekleri
![Tahmin 1](indir%20(3).png)
![Tahmin 2](indir%20(4).png)
