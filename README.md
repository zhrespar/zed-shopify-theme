<h1 align="center">
  <img src="./assets/zed-logo-full.png" alt="ZED Sport Lifestyle" width="220"><br>
  ZED Sport Lifestyle — Shopify Teması
</h1>

<p align="center">
  Pilates ve yoga ekipmanları için tasarlanmış, tamamen özel bir Shopify e-ticaret teması.<br>
  <a href="https://zedsportlifestyle.com"><b>zedsportlifestyle.com</b></a>
</p>

<p align="center">
  <img alt="Shopify" src="https://img.shields.io/badge/Shopify-Online%20Store%202.0-7AB55C?logo=shopify&logoColor=white">
  <img alt="Liquid" src="https://img.shields.io/badge/Liquid-Theme-582F0E">
  <img alt="Dil" src="https://img.shields.io/badge/Dil-TR%20%2F%20EN-e3a2aa">
  <img alt="Bağımlılık" src="https://img.shields.io/badge/Ba%C4%9F%C4%B1ml%C4%B1l%C4%B1k-yok-93a27a">
</p>

<p align="center">
  <img src="./assets/zed-hero-moodboard.jpg" alt="ZED görsel dünyası" width="760">
</p>

---

## İçindekiler

- [Hakkında](#hakkında)
- [Öne çıkan özellikler](#öne-çıkan-özellikler)
- [Sayfalar](#sayfalar)
- [Tasarım dili](#tasarım-dili)
- [Proje yapısı](#proje-yapısı)
- [Kurulum ve geliştirme](#kurulum-ve-geliştirme)
- [Yayına alma](#yayına-alma)
- [Lisans](#lisans)

## Hakkında

ZED, dört renkte (kahverengi, matcha yeşili, pembe, krem) sunulan pilates/yoga ekipman setlerini satan bir Türk spor-yaşam markasıdır. Bu tema Shopify'ın [Skeleton Theme](https://github.com/Shopify/skeleton-theme) iskeleti üzerine sıfırdan tasarlandı; hiçbir hazır tema, sayfa oluşturucu ya da harici JavaScript kütüphanesi kullanılmadı.

- **Saf Liquid + CSS + vanilla JS**, sıfır npm bağımlılığı
- **Online Store 2.0**: JSON şablonlar, bölümler (sections) ve tema düzenleyiciden yönetilebilir ayarlar
- **Türkçe öncelikli**, İngilizce çeviri dosyalarıyla iki dilli
- **Mobil öncelikli**, `prefers-reduced-motion` desteği ve erişilebilir işaretleme

## Öne çıkan özellikler

| Alan | Özellik |
| --- | --- |
| **Ürün / mağaza** | Renk seçimine göre değişen galeri, "Kargo ücretsiz" rozeti, fiyat yanında güvenli ödeme etiketi, sağdan açılan yarı saydam "Sepete eklendi" paneli |
| **Kit hikâyesi** | Set parçalarının dekupe görselleriyle anlatıldığı kaydırmalı bölüm, GPU dostu animasyonlar |
| **Sepet** | Dönen neon (yeşil-pembe-kahve) kenarlı ara toplam kartı |
| **Hesabım** | Video arka planlı karşılama, dönen dairesel "ZED LIFESTYLE" yazısı, kayan kutu bandı, profil ve sipariş kartları |
| **ZED Dünyası** | Marka hikâyesi sayfası, çizgili pembe kapanış bölümü |
| **Header** | Arka plansız, sayfa tonuna göre açık/koyu renge geçen menü (`data-header-tone`) |
| **Footer** | Menü, yasal bağlantılar, WhatsApp/e-posta ve Instagram, TikTok, Facebook, YouTube butonları — hepsi tema düzenleyiciden değiştirilebilir |
| **Performans** | Kritik CSS (`assets/critical.css`), bölüm başına `{% stylesheet %}`, WebP görseller, tembel yükleme |

## Sayfalar

| Şablon | Bölüm(ler) | Açıklama |
| --- | --- | --- |
| `index.json` | `zed-hero`, `zed-brand-intro`, `zed-kit-story`, `zed-featured-collections`, `zed-philosophy`, `zed-world-teaser`, `zed-trust` | Ana sayfa |
| `collection.json` | `zed-shop` | Mağaza: renk seçimi, sepete ekleme paneli |
| `product.zed-kit.json` | `product`, `zed-kit-story`, `zed-trust` | ZED set ürün sayfası |
| `page.zed-world.json` | `zed-world` | ZED Dünyası |
| `page.about.json` | `zed-about` | Hakkımızda |
| `page.contact.json` | `zed-contact` | İletişim |
| `page.account.json` | `zed-account-home` | Giriş sonrası Hesabım |
| `cart.json` | `cart` | Sepet |

## Tasarım dili

| Renk | Kod | Kullanım |
| --- | --- | --- |
| Kahverengi | `#582F0E` | Ana metin, butonlar |
| Pembe | `#F8E6E4` / `#e3a2aa` | Zeminler, vurgular, checkout |
| Matcha | `#93a27a` | Birincil CTA, detaylar |
| Krem | `#fbf3e6` | Koyu zeminde metin |

<p align="center"><img src="./assets/zed-brand-palette.png" alt="Marka paleti" width="560"></p>

## Proje yapısı

```
.
├── assets      # Görseller, video, critical.css
├── blocks      # Tema blokları
├── config      # Tema ayarları (settings_schema / settings_data)
├── layout      # theme.liquid, password.liquid
├── locales     # tr.default.json (varsayılan), en.json + schema çevirileri
├── sections    # zed-* özel bölümler, header, footer, cart …
├── snippets    # Navigasyon, ürün kartı, ZED Dünyası/Hakkımızda gövdeleri …
└── templates   # JSON sayfa şablonları
```

## Kurulum ve geliştirme

Gereksinim: [Shopify CLI](https://shopify.dev/docs/api/shopify-cli)

```bash
git clone https://github.com/zhrespar/zed-shopify-theme.git
cd zed-shopify-theme
shopify theme dev --store <magaza>.myshopify.com
```

Her değişiklikten sonra tema denetimi:

```bash
shopify theme check --fail-level error
```

## Yayına alma

Yalnızca değişen dosyaları canlı temaya göndermek için:

```bash
shopify theme push --store <magaza>.myshopify.com --theme <tema-id> --only sections/zed-shop.liquid
```

## Lisans

Tema, Shopify Skeleton Theme iskeleti üzerine kuruludur; iskelet kodu [LICENSE.md](./LICENSE.md) koşullarına tabidir. ZED adı, logosu, ürün fotoğrafları ve tüm marka görselleri ZED Sport Lifestyle'a aittir ve izinsiz kullanılamaz.
