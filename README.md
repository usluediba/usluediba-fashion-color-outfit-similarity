Proje Özeti
Doğrudan Colab Veri Akışı: Yaklaşık 23 GB boyutundaki veri seti yerel bilgisayara indirilmeden, Kaggle API (kaggle.json) aracılığıyla doğrudan Google Colab çalışma ortamına çekilerek işlenmiştir.

Renk Sınıflandırma (MobileNetV2): En sık görülen 8 temel renk sınıfı (Black, White, Blue, Brown, Grey, Red, Green, Pink) için her sınıftan 1.000 adet olmak üzere toplam 8.000 dengelenmiş ürün görseliyle transfer öğrenme modeli eğitilmiştir (yaklaşık yüzde 58-62 doğruluk).

Görsel Benzerlik ve Kombin Önerisi: MobileNetV2 (include_top=False, pooling="avg") mimarisinden elde edilen 1.280 boyutlu görsel embedding vektörleri ve kosinüs benzerliği (cosine_similarity) kullanılarak seçilen bir referans ürüne görsel olarak en yakın ürünler ile kategori (Apparel), mevsim ve kullanım alanına uyumlu tamamlayıcı parçalar önerilmektedir.
Kullanılan Teknolojiler

Dil ve Ortam: Python, Google Colab

Derin Öğrenme ve Görüntü İşleme: TensorFlow / Keras (MobileNetV2), NumPy, Pillow (PIL)

Veri Analizi ve Benzerlik Hesaplama: Pandas, Scikit-learn (cosine_similarity), Matplotlib

Çalıştırma Notları

Depodaki .ipynb dosyasını Open in Colab veya Google Colab üzerinden açın.

Kaggle hesabınızdan edindiğiniz kaggle.json API dosyasını Colab ortamına yükleyerek veri seti indirme hücresini çalıştırın.

Eğitim ve özellik çıkarımı adımlarını sırayla çalıştırarak renk tahminlerini ve örnek kombin önerilerini görüntüleyebilirsiniz.
