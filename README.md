# Teşhis

**Wi-Fi bağlı, ama hiçbir site açılmıyor. Modemi yeniden başlatmadan önce neye bakarsın?**

Teşhis’i tam da böyle anlar için geliştirdim. Bilgisayarının IP adresi alıp almadığını, dışarıya bağlanıp bağlanamadığını ve site adlarını çözümleyip çözümleyemediğini ayrı ayrı kontrol ediyor. Bir sorun bulduğunda da ilk olarak neyi deneyeceğini Türkçe anlatıyor.

**[Windows için indir (.zip)](https://github.com/talhamemis/Teshis/releases/download/v2.0.0-beta.2/Teshis-Windows.zip) · [Linux için indir (.deb)](https://github.com/talhamemis/Teshis/releases/download/v2.0.0-beta.2/teshis_2.0_all.deb)**

Teşhis 2.0 · Beta 2 · Deneme sürümü

## Windows 11’de bir tarama

Bu bilgisayarda 17 kontrolden 13’ü geçti. **Uyarı** sekmesine tıkladığında geriye incelemen gereken dört sonuç kalıyor. Örneğin aşağıdaki “Kod 28” uyarısında hangi aygıtın sürücüsüne bakman gerektiğini ve Aygıt Yöneticisi’ni nasıl açacağını görebilirsin.

![Windows 11’de Teşhis taraması, yeniden başlatma ve aygıt uyarıları](https://raw.githubusercontent.com/talhamemis/Teshis/main/ekranlar/windows-11.png)

*Windows 11’de yeni tasarımın önizlemesi. İndireceğin Beta 2’de menü ve düğme yerleşimi farklı.*

## Linux Mint’te bağlantı sorununu bulmak

Baştaki Wi-Fi örneğine dönelim. Aşağıda IP adresi, ağ geçidi ve internet erişimi kontrolleri geçmiş. **DNS çözümleme** başarısız olmuş. Yani bilgisayar dışarıya ulaşabiliyor ama denenen sitenin adını IP adresine çeviremiyor. İlk bakılacak yer DNS ayarları.

![Linux Mint’te başarılı internet erişimi ve başarısız DNS kontrolü](https://raw.githubusercontent.com/talhamemis/Teshis/main/ekranlar/linux-mint.png)

*Linux Mint ekranında örnek tarama verileri kullanıldı.*

## Birinden yardım isterken

“Bende internet yok” diye mesaj atmak yerine **Destek özetini kopyala** düğmesiyle hangi kontrollerin takıldığını paylaşabilirsin. Ayrıntıları saklamak istersen HTML raporunu daha sonra internet bağlantısı olmadan da açabilirsin.

## Kurulum

- **Windows 10 / 11** — ZIP dosyasına sağ tıkla, **Tümünü ayıkla** seçeneğini kullan. Açılan Teshis klasöründe **Kur.bat** dosyasını çalıştır.
- **Linux Mint / Ubuntu** — Bu paket sistemde Python 3.12 gerektiriyor. DEB dosyasını paket yöneticisiyle açıp **Kur** seçeneğine tıkla.

İlk uyarıyı okuduğunda ne yapacağını anlayabildin mi? Takıldığın yerde bana işletim sistemini ve hangi cümlenin kafanı karıştırdığını yazman yeterli.

Talha Memiş

[Tüm sürümler](https://github.com/talhamemis/Teshis/releases) · [SHA-256 doğrulama değerleri](https://github.com/talhamemis/Teshis/releases/download/v2.0.0-beta.2/SHA256SUMS)
