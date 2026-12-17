# QR Kodların Çalışma Mantığı
## Nerede karşılaştım?
QR kodlarla günlük hayatta ürün ambalajlarında, restoran menülerinde, etkinlik afişlerinde ve ödeme işlemlerinde karşılaştım. 
Bu kadar hayatımızda olan bu kodların nasıl oluşturulduğunu, bilgileri nasıl sakladığını ve telefonlar tarafından nasıl okunduğunu merak ettim.
## Ne öğrendim?
QR kod, Quick Response (Hızlı Yanıt) kodunun kısaltmasıdır. İlk olarak 1994’de Japonya'da otomotiv endüstrisi için geliştirilmiştir.
QR kodlarını okumak için telefonunuzun kamerasını QR koda doğrulttuğunuzda, kod tarayıcı yazılımı modülleri analiz eder ve kodlanmış veriyi çözer.
QR kodların önemli özelliklerinden biri hata düzeltme sistemidir. Kodun bir bölümü kirlenmiş veya zarar görmüş olsa bile belirli koşullarda bilgiler yeniden elde edilebilir.
Örneğin, bir QR kodunun yüzde 30'u hasar görse bile veri hâlâ doğru şekilde okunabilir.
## Örnek
```
import cv2

resim = cv2.imread("qr-kod.png")
okuyucu = cv2.QRCodeDetector()

veri, noktalar, _ = okuyucu.detectAndDecode(resim)

print("QR kodun içindeki bilgi:", veri)

Bu kod, qr-kod.png adlı QR kod görselini analiz eder ve kodun içinde saklanan bilgiyi ekrana yazdırır.
Böylece telefon kamerasının QR kodu okuyarak bilgiyi çözme işlemini bilgisayarda örneklemiş oluruz.

```
## Kaynak
https://www.webtekno.com/qr-kodlari-nasil-calisir-guvenli-mi-h147019.html
