**🍉 Fruit Game with Hand Tracking**

Gerçek zamanlı el hareketleriyle meyve kesmeye çalışılan tek kişilik bir oyun.
OpenCV ve MediaPipe kullanarak el takibi yapar, Pygame ile ses efektleri ve müzik ekler, gerçek zamanlı olarak meyveleri kesmeni sağlar

---
Özellikler
- El hareketi ile meyve kesme
- 3 meyve üst üste kaçarsa 1 can kaybı
- Kalp yakalayarak +1 can kazanma (oyun boyunca yalnızca bir kez)
- Arka plan müziği ve kesme efekti
- Canlar bitince Game Over

Oyun Kontrolleri
    • Space: Oyunu başlat
    • R:  Yeniden başlat
    • Q: Çıkış

---
**Kurulum ve Kullanım**
Python 3.8+ sürümünün yüklü olduğundan emin olun.
python -m venv venv
source venv/bin/activate  # Linux / macOS
venv\Scripts\activate     # Windows
Gerekli paketleri yükleyin
py. dosyasındaki görsel yollarını projenize göre düzenleyin
python dosyasını çalıltırın.
__
Bu proje, @stereo.drift Instagram hesabında paylaşılan
"Cursed Captcha Slicing Fruit" konseptinden ilham alınarak geliştirilmiştir.

Oyun müziği: Fun.mp3 by Eggy Toast, source: Free Music Archive (License: CC-BY-NC-SA)
