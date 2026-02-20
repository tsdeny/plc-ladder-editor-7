# 🚀 PLC Ladder Editor Pro - PWA

Professional PLC Ladder Logic Programming Tool

## ✨ Özellikler

- ✅ Network bazlı paralel dallar
- ✅ Eleman bazlı paralel dallar
- ✅ Siemens %DB adresleme
- ✅ Timer (TON, TOF, TP) - 4 pin görsel
- ✅ Counter (CTU, CTD)
- ✅ Gerçek zamanlı simülasyon
- ✅ PWA (Offline çalışma)
- ✅ Touch optimizasyonu

## 📱 Kurulum

### 1. Icon'ları Hazırla

`icons/` klasörüne ekle:
- `icon-192.png` (192x192)
- `icon-512.png` (512x512)

Icon oluştur: https://realfavicongenerator.net/

### 2. GitHub'a Yükle

1. Repository oluştur: `plc-ladder-editor`
2. **PUBLIC** seç
3. Tüm dosyaları yükle
4. Settings → Pages
5. Branch: `main` → Save
6. 5-10 dakika bekle

### 3. Mobilde Aç

URL: `https://USERNAME.github.io/plc-ladder-editor/`

**iOS (Safari):**
1. URL'i aç
2. Paylaş → Add to Home Screen
3. Icon home screen'de!

**Android (Chrome):**
1. URL'i aç
2. Menü → Add to Home screen
3. App gibi çalışır!

## 🎯 Kullanım

1. **I/O Tanımla:** I/O sekmesinden giriş/çıkış ekle
2. **Program Yaz:** Editör sekmesinde ladder diyagram oluştur
3. **Simüle Et:** Simülasyon sekmesinde test et
4. **Kaydet:** Programı .json olarak kaydet

## 🔧 Özellikler Detay

### Network Bazlı Paralel
- Network header → "➕ Paralel Dal"
- Tamamen ayrı logic dalları

### Eleman Bazlı Paralel
- Elemana long press (500ms)
- "Paralel Eleman Ekle"

### Siemens Adresleme
- Timer: `%DB1.DBX0.0`
- Counter: `%DB2.DBX0.0`
- Çıkış: `%DB1.DBX0.0.Q`

### Timer 4-Pin Görsel
```
     IN↓
┌─────────┐ → 
│   TON   │
│ DB1.0.0 │
└─────────┘ Q →
     ET↑
```

## 📄 Lisans

Copyright (c) 2025 - All Rights Reserved
Proprietary and Confidential

## 🆘 Destek

Sorun bildirmek için GitHub Issues kullanın.

---

**Versiyon:** 1.0.0  
**Durum:** Production Ready 🚀
