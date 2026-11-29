# BSAT Kulüp Sunucusu

- **Hazırlayan:** Tuğba Yakalı
- **Yayın Portu:** 8051

## Adım Adım Yapılanlar

- **Adım 0 – Depo ve SSH:** GitHub'da `bsat-kulup-sunucu` deposunu açtım, SSH bağlantısını kurup depoyu yerel makineye klonladım ve kanıt klasörünü oluşturdum.
- **Adım 1 – Makineyi Tanıma:** Bellek, kök disk alanı, işlemci çekirdek sayısı ve ağ arayüz/IP bilgilerini kontrol edip sırasıyla kanıt dosyasına kaydettim.
- **Adım 2 – Kulüp Klasörü ve İzinler:** `kulup` grubunu oluşturup kullanıcıma ekledim, `/srv/kulup` dizinini açtım ve sahiplik ile okuma/yazma/gezinme izinlerini ayarladım.
- **Adım 3 – Web Sunucusu (Nginx):** Nginx'i kurup portunu `8051` ve kök klasörünü `/srv/kulup` olarak güncelledim, ayarları test edip servisi yeniden başlattım ve açılışa ekledim.
- **Adım 4 – Duyuru Betiği ve Cron:** `duyurular.txt` kaynağından `/srv/kulup/index.html` üreten `duyuru.sh` betiğini yazıp çalıştırılabilir yaptım ve her 5 dakikada bir çalışacak şekilde `cron`'a ekledim.
- **Adım 5 – Ağdan Kontrol:** `8051` portunun dinlendiğini doğruladım ve `curl` ile `200 OK` yanıt başlığını alıp tarayıcıdan sayfayı kontrol ettim.
- **Adım 6 – Günlükler:** `nginx` servisinin `systemd` günlüklerini ve erişim günlüğünün son satırlarını inceleyip kanıt dosyasına aldım.
- **Adım 7 – Yedek Alma:** `/srv/kulup` klasörünü tarihli `.tar.gz` arşivi olarak `~/yedek` altına yedekledim ve arşiv içeriğini açmadan listeledim.

## Yapay Zekâ Kullanımı

Komutların sözdizimi, hata ayıklama ve adım sıralaması için yapay zekâ desteği aldım; ancak çalıştırılan her komutu ve üretilen tüm terminal çıktılarını kendi ekranımda kontrol edip doğruladım.
