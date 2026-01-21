# HaberWeb - Modern Haber Sitesi Şablonu

NTV, Hürriyet ve Onedio gibi popüler Türk haber sitelerinden ilham alınarak oluşturulmuş modern ve responsive haber sitesi şablonu.

## Özellikler

- 🎨 Modern ve temiz tasarım
- 📱 Tam responsive (mobil, tablet, masaüstü uyumlu)
- ⚡ Hızlı ve optimize edilmiş
- 🔍 Arama özelliği
- 📰 Son dakika haberler bölümü
- 🔥 Trend haberler widget'ı
- 📧 Bülten abonelik formu
- 🌐 Sosyal medya entegrasyonu
- 🎯 SEO dostu yapı

## Dosya Yapısı

```
NEWSWEB/
├── index.html      # Ana HTML dosyası
├── styles.css      # Stil dosyası
├── script.js       # JavaScript dosyası
└── README.md       # Bu dosya
```

## Kurulum

1. Proje klasörüne gidin:
```bash
cd NEWSWEB
```

2. Bağımlılıkları yükleyin:
```bash
npm install
```

## Kullanım

### Development Server

Development server'ı başlatmak için:
```bash
npm run dev
```

Bu komut otomatik olarak tarayıcınızda `http://localhost:3000` adresini açacaktır.

### Build

Production build oluşturmak için:
```bash
npm run build
```

### Preview

Build edilmiş projeyi önizlemek için:
```bash
npm run preview
```

### Ngrok ile İnternete Açma

Siteyi ngrok ile internete açmak için:

1. Development server'ı başlatın:
```bash
npm run dev
```

2. Başka bir terminal'de ngrok'u başlatın:
```bash
npm run tunnel
```

Ngrok size bir URL verecek (örn: `https://abc123.ngrok.io`). Bu URL'i paylaşarak sitenize erişilebilir.

Detaylı bilgi için `NGROK.md` dosyasına bakın.

**Not:** İnternet bağlantısı gereklidir (Font Awesome CDN için)

## Özelleştirme

### Renkler
`styles.css` dosyasındaki `:root` değişkenlerini düzenleyerek renkleri özelleştirebilirsiniz:

```css
:root {
    --primary-color: #d32f2f;    /* Ana renk */
    --secondary-color: #1976d2;  /* İkincil renk */
    --dark-color: #212121;       /* Koyu renk */
    /* ... */
}
```

### İçerik
- Haber başlıklarını ve içeriklerini `index.html` dosyasında düzenleyin
- Görselleri kendi görsellerinizle değiştirin
- Kategorileri ve menü öğelerini ihtiyacınıza göre güncelleyin

### Fonksiyonellik
- Arama, bülten ve "daha fazla yükle" butonları için gerçek backend entegrasyonu ekleyebilirsiniz
- `script.js` dosyasında ilgili fonksiyonları güncelleyin

## Tarayıcı Desteği

- Chrome (son 2 versiyon)
- Firefox (son 2 versiyon)
- Safari (son 2 versiyon)
- Edge (son 2 versiyon)

## Lisans

Bu proje eğitim ve kişisel kullanım amaçlıdır.

# newswebv1
