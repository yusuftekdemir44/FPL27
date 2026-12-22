# Futbol Dünyası V2

Mobil uyumlu futbol yönetim simülasyonu. GitHub Pages için hazırlanmıştır.

## Kurulum
Depodaki dosyaların tamamını ana dizine (root) yükleyin: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`.
GitHub Pages kaynağı `main` ve `/ (root)` olmalıdır.

## Özellikler
- Süper Lig ve 1. Lig için 36 kulüplük oynanabilir başlangıç havuzu
- Kulüp bütçesi ve teknik direktör düzenleme
- Futbolcu reytingi ve piyasa değeri düzenleme
- Kulüpler arası bonservisli transfer
- 34 haftalık lig simülasyonu ve puan durumu
- Sezon geçişi ve futbolcu gelişimi
- Tarayıcıda otomatik kayıt, JSON yedek alma/yükleme
- PWA manifest ve service worker

## Veri notu
Başlangıç kadroları prototip amaçlı otomatik oluşturulmuş demo kadrolardır. Gerçek 2026/27 tescilli kadrolar değildir. Yayın öncesi güncel federasyon/kulüp verileriyle değiştirilmelidir.


## Gerçek veri başlangıç paketi (kısmi)
`real_players_seed.json` dosyası, doğrulanabilen sınırlı sayıda futbolcuyu içerir. EA SPORTS FC 27 reytingleri ve Transfermarkt piyasa değerleri ayrı alanlardır. Bu paket tam kadro değildir; eksik oyuncuların gerçekmiş gibi sunulmaması için diğer demo kadrolar açıkça belirtilir.
