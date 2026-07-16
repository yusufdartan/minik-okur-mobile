# 📚 Minik Okur - İnteraktif Çocuk Eğitim Platformu

**Minik Okur**, ilköğretim çağındaki çocukların okuma-yazma süreçlerini oyunlaştırma (gamification) prensipleriyle destekleyen, öğretmenlerin ödev takibi yapabildiği ve çocukların öğrenirken eğlendiği hibrit bir eğitim platformudur. Google Play Store'da yayındadır.

## 🚀 Öne Çıkan Özellikler
*   **RPG Oyunlaştırma:** Sadece eğitim değil, yıldız/can sistemi ve özelleştirilebilir avatarlarla (panda, astronot vb.) desteklenmiş çok katmanlı bir deneyim.
*   **Aktif Geri Bildirim:** `MascotWidget` ile karakterlerin öğrenme durumuna göre (doğru/yanlış/düşünme) anlık duygu değişimi ve kombo efektleri.
*   **Hibrit Senkronizasyon:** Çevrimdışı (offline) öğrenme yeteneği ile yerel veri tutma (SharedPreferences) ve internete bağlanınca Firebase (Firestore) ile sınırsız senkronizasyon.
*   **Eğitmen Paneli:** `ClassroomService` entegrasyonu ile öğretmenlerin sınıf yönetimi, ödev atama ve öğrenci gelişim takibi yapabildiği bütüncül panel.
*   **İşitsel Destek:** `audioplayers` ve `flutter_tts` entegrasyonu ile çok duyulu (multisensory) öğrenme desteği.

## 🛠️ Teknik Mimari
*   **Framework:** Flutter (Dart)
*   **State Management:** Provider & Singleton Servis Mimarisi (RewardService, EnergyService, AuthService)
*   **Backend & Veri:** Firebase Firestore, SharedPreferences (Yerel önbellekleme)
*   **UX/UI:** Çocukların dikkat süresi düşünülerek tasarlanmış, haptik geri bildirimli (Haptic Feedback) duyarlı arayüzler.

## 🔗 Uygulama Linki
Uygulamayı Google Play Store üzerinden inceleyebilirsiniz:
[Minik Okur - Google Play Store](https://play.google.com/store/apps/details?id=com.minikokur.uygulama&pcampaignid=web_share)

## 📝 Mühendislik Yaklaşımı ve Zorluklar
Proje geliştirme sürecinde, 10'dan fazla bağımsız state'i (zamanlayıcı, enerji durumu, maskot animasyonu, kombo skoru) eşzamanlı yönetmek için **Servis Tabanlı Mimari** kullanılmıştır. İnternet kesintilerinde dahi kesintisiz deneyim sunmak adına yerel veri tabanı ile bulut verisinin (Firebase) entegrasyonu en kritik mühendislik çözümüdür.

## 🏫 Mağaza ve SEO (ASO)
Uygulama, mağazada şu anahtar kelimelerle optimize edilmiştir:
*   *Eğitim:* Okul öncesi eğitim, ilkokul okuma yazma, harf öğrenme, interaktif okuma, öğretmen ödev takibi.
*   *Oyun:* Eğitici çocuk oyunları, zeka oyunları, heceleme oyunları, ödüllü eğitim uygulaması.

---
*Proje; mobil mimari tasarımı, state management, gerçek zamanlı veritabanı senkronizasyonu ve mağaza (deployment) süreçlerini kapsayan tam döngülü bir mühendislik ürünüdür.*
