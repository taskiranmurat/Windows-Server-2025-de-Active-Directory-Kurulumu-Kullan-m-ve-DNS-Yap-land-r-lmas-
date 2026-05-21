# Windows-Server-2025-de-Active-Directory-Kurulumu-Kullanımı-ve-DNS-Yapılandırılması
Windows Server 2025 de Active Directory Kurulumu,Kullanımı ve DNS Yapılandırılması

Bu çalışma, Windows Server 2025’in yönetim özelliklerini kullanarak bir  Domain mimarisi oluşturmayı kapsar. Süreç Domain Controller kurulumu, AD ile entegre DNS konfigürasyonu, Organizational Unit (OU) hiyerarşisinin tasarımı ve kullanıcı/grup bazlı merkezi yetkilendirme adımlarından oluşmaktadır. 

## Yöntem ve Teknik Özellikler

Bu çalışma, sanallaştırma platformu olarak VMware kullanılarak, ana işletim sistemi (Host OS) üzerinde bağımsız bir sanal makine ve izole bir kurumsal ağ topolojisi içerisinde gerçekleştirilmiştir. 
Sistem inşası sırasında Windows Server 2025 kullanılmıştır.Kimlik doğrulama, nesne hiyerarşisi ve rol tabanlı servisler  yapılandırılmıştır. Kurulum sürecinde,  statik IP planlaması yapılmış, ardından `AD DS` ve `DNS` rolleri birbirine entegre şekilde sisteme dahil edilmiştir. 

**AD kurulduktan sonra kullanıcı,grup ve organize unitler oluşturulmuştur. Client tarafından domaine join olunmuştur ve GPO kullanılarak wallpaper ve banner title test edilmiştir.DNS server yönetiminde reverse zone lookup ve sorgu logları açılmıştır. Her biri screen shotlarla desteklenmiş ve anlatılmıştır.**

## Sistem Mimarisi ve Bileşen Tablosu

| Bileşen / Özellik | Kullanılan Teknoloji / Versiyon |
| :--- | :--- |
| **Sunucu İşletim Sistemi** | Windows Server 2025 |
| **Sanallaştırma Ortamı** | VMware Workstation |
| **Etki Alanı Rolü** | Root Domain Controller |
| **Etki Alanı Adı (FQDN)** | murat.local |
| **Forest/Domain Fonksiyon Seviyesi** | Windows Server 2025 |
| **Dinamik İsim Çözümleme** | Active Directory-Integrated DNS |
| **Organizasyonel Altyapı** | Departman Bazlı OU Yapısı (IK, IT, Satış, Muhasebe) |
| **Sistem Mimarisi** | x86_64 (64-bit) |


## Sanal Makine Oluşturma(VM) ve Windows Server Kurulumu 

<img width="509" height="532" alt="image10" src="https://github.com/user-attachments/assets/0d34ae22-0e89-484f-8227-a3cd1928b20f" />

Vmware de sağ tıklayıp "new virtulal machine" dedikten sonra kendi kaynağımız göre makinemizi oluşturabiliriz. Yukarıdaki bilgilerle oluşturulmuştur ve iso vm kurulduktan sonra takılmıştır. 

Daha sonra power tuşuna tıkladıktan sonra windows server kurulumumuz başlar dil ve klavye seçimi yapıldıktan sonra server kurulmuş olacaktır.

<img width="1045" height="774" alt="image17" src="https://github.com/user-attachments/assets/b03a5279-454a-4044-a2d0-cef8c5dfa894" />


### Windows Server İp Atama ve Güncelleme

<img width="766" height="665" alt="image11" src="https://github.com/user-attachments/assets/53aeaf0b-60c8-4b35-9b3f-856b59c5996d" />

**Control Panel>Network and Internet>Network Connections>ethernet(sağ tık properties\ınternet protocol version 4 > properties** bu yoldan statik ip verilmiştir servera. Dns servera şu anlık 1.1.1.1 verilmiştir ve updateler ve roller indirileceği için dns kurulduktan sonra dns serverın ip'si verilecektir yani bu makinenin ip'si.

Daha sonra saat ve lokasyon tanımlandı **(contol panel>clock date)**,server ismi verildi(control paneş>system>advanced system setting) ve updateler yapılmıştır.

## Server Manager'da Active Directory Rolü Ekleme ve Kurulumu


#### Active Directory Nedir?
Active Directory, bir ağ üzerindeki kullanıcılar, bilgisayarlar ve yazıcılar gibi tüm nesneleri merkezi bir veritabanında tutan ve yöneten Microsoft dizin hizmetidir. Kurumsal ağlarda kimlik doğrulama ve yetkilendirme süreçlerini tek bir merkezden kontrol eder.

* **Temel İşlevleri:**
  * **Merkezi Yönetim:** Tüm ağ kaynaklarının tek bir noktadan idaresini sağlar.
  * **Kimlik Doğrulama:** Kullanıcıların ağa güvenli bir şekilde giriş yapmasını doğrular.
  * **Yetkilendirme:** Kullanıcıların hangi dosya veya servislere erişebileceğini belirler.
  * **Hiyerarşik Düzen:** Nesneleri departmanlara (OU) ayırarak karmaşıklığı önler.


### Servera Rol Ekleme

<img width="980" height="663" alt="image2" src="https://github.com/user-attachments/assets/9a0a9442-caf1-4702-b6fb-bc35dd2a218a" />

Server Manager da role ve features bölümünde tıkladıktan sonra domain servis için active directory domain servisi seçmemiz gerekiyor. Seçtikten sonra install butonuna tıklayıp kurarız artık bu bir domain controller olur.


### Domain ve Active Directory Kurulumu

<img width="758" height="554" alt="image20" src="https://github.com/user-attachments/assets/1005c562-6b3a-4aed-9416-8615db5e27f7" />

Yeni bir domain kuracağımız için root yani biz ilk ağaç olacağımız için “add a new forest” seçmeliyiz ve domain ismini vermeliyiz. 

Bizim domain ismimiz **murat.local** olarak oluşturulmuştur. next diyerek devam ederiz.


<img width="751" height="550" alt="image5" src="https://github.com/user-attachments/assets/4e2d388e-bcee-4640-8291-8ad849995e67" />

Domain contorller ayarıdır.

* **Functional Level:** Domain yapımızda kullanılabilecek en eski Windows Server sürümünü belirler. 
* **DNS Server:** İşaretli olması şarttır. Active Directory, bilgisayarların birbirini bulması için DNS'e ihtiyaç duyar. Bu sunucu aynı zamanda DNS sunucusu görevini de üstlenecektir. 
* **GC:** Domain içindeki tüm nesnelerin bir kopyasını tutar.
* **Directory Services Restore Mode:** Bu şifre, sistemin normal açılmadığı veya Active Directory veritabanının bozulduğu durumlarda "güvenli mod" benzeri bir ekranda tamir yapmak için kullanılır.


<img width="770" height="558" alt="image21" src="https://github.com/user-attachments/assets/f65925d2-3a5d-4c0d-b749-f966051f08d4" />


Sistemin eski nesil cihazlar ve uygulamalarla uyumluluk için kullanacağı NetBIOS ismini belirlediği aşamadır. NetBIOS ismi, domain adınızın (örneğin murat.local) nokta içermeyen genellikle 15 karakterle sınırlı kısa halidir. 


Pathler olduğu gibi kalır. Özet ekranı da gördükten sonra install ile kurarız. Kurduktan sonra makineyi yeniden başlatır ve domain controllerımız kurulmuş olur.

<img width="275" height="58" alt="image13" src="https://github.com/user-attachments/assets/d0841578-e3af-4592-9bcd-dccc3c1a92bd" />

FQDN imiz **ServerAD.murat.local** oldu artık murat.local domainimiz etrafta.

### Domaine Join Etme

Join etmeden önce client’ı dns serverın ip adresini yazmamız gerekir bizim senaryomuz da **hem active directory hem de dns aynı server olduğu için 192.168.1.150 adresini clienta yazdık.** Daha sonra system>domain or workgroup>change>domain yerinden domaine join oluruz.

<img width="417" height="462" alt="image14" src="https://github.com/user-attachments/assets/780f901a-680d-4a76-aba4-724565a76e58" />

Kimlik bilgisi ekranı geldiğinde username ve password girdikten sonra domaine katılmış oluruz.

### Domainde Kullanıcı ve Grup Oluşturma

Şirkette 5 kişi çalışıyor olacak 2 kişi IT de biri domain admin olacak diğeri ise account ve server operator olacak. Muhasebe de bir kişi, pazarlama da bir kişi ve İK’ da bir kişi olarak kullanıcılar oluşturulacak ve gruplara dağılacaktır. 

**Active directory users ve computer** bölümünden kullanıcıları oluşturacağız ve grupları da oluşturcaz userları oluşturduğumuz grupların içine atıcaz organize unitleri de oluşturucağız gpo için önemli onlar.

<img width="618" height="118" alt="image1" src="https://github.com/user-attachments/assets/2415b6a1-203b-4de6-aa5d-18b6d9712f4b" />

Kullanıcılar  oluşturuldu. Murat Taşkıran domain admin, Melek server operator ve account operator olarak atandı.

<img width="195" height="328" alt="image8" src="https://github.com/user-attachments/assets/2da3885f-85ec-4cab-8f25-af34b0d1c9a9" />

Organization unitleri de bu şekilde oluşturuldu. Kullanıcıları da gerekli yerlere göndeririz. Murat ve Melek IT’ye,Ayşe satışa, Ali Muhasebeye, Veli IK’ya. 

<img width="639" height="87" alt="image18" src="https://github.com/user-attachments/assets/e9a35cf7-c9e1-4a5d-a7ef-13b6ec0cdd6c" />

Grupları da oluşturduk mesela bilgisayarlara RDP yapmak istediğimiz de tek tek isim girmek yerine grupları gireriz daha rahat ve temiz olur.


## Group Policy Management

Active Directory ortamındaki kullanıcı ve bilgisayarların ayarlarını tek bir merkezden toplu halde yönetmeye yarayan bir yönetim mekanizmasıdır. 

Her şeye başlamadan önce bir backup almak iyidir. Ve **“default domain policy” ve “default domain controller policy”** dokunulmaz.  Group policy managementa girdiğimiz de  forestımızın altında group policy objects sağ tık yaptığımız da backup all diyerek hepsini backuplayabiliriz.


### GPO ile Banner ve Wallpaper Ekleme

Banner da bilgisayar açılırken “ Bu sistem murat.local tarafından yönetilmektedir.” yazısı çıkacak. **Computer Configuration > Windows Settings > Security Settings > Local Policies > Security Options  (Message text for users attempting to log on )** burada yapabiliriz.


Wallpaper da bilgisayar açıldıktan sonra bütün clientlar da aynı aynı wallpaper gözükecek. **User Configuration -> Administrative Templates -> Desktop -> Desktop -> Desktop Wallpaper** burada yapılandırılır. Desktopta bir klasör oluşturuldu ve içine wall.jpg adında bir resim var onu da buraya paylaştırıldı **server\it\wall.jpg** diyerek. Klasörde securityden herkese açtık paylaşımı.

<img width="939" height="487" alt="image22" src="https://github.com/user-attachments/assets/ad4e7499-036b-4f45-8502-0c6e36a963a9" />

banner ve wallpaper adı verdiğimiz gpo departmanlara linklendi bütün departmanlara uygulanacak banner ve wallpaper.

<img width="1018" height="772" alt="image4" src="https://github.com/user-attachments/assets/2b7b96ad-a5ec-4913-851d-8bfdfb1577d0" />

Ali kullanıcısı ile girdiğimiz de wallpaperı almış olduğunu gördük.


<img width="528" height="277" alt="image15" src="https://github.com/user-attachments/assets/baca62b0-feea-458d-8a54-231de2a1407e" />

banner ve title da bu şekilde test edilmiştir.


## DNS Server Yönetimi 

### DNS Server Nedir?

DNS (Domain Name System) Server, ağ üzerindeki cihazların birbirleriyle iletişim kurabilmesi için karmaşık IP adreslerini (örn: 192.168.1.150) anlamlı alan adlarına (örn: ServerAD.murat.local) dönüştüren bir rehber servisidir. Active Directory ortamında sadece isim çözümlemekle kalmaz, aynı zamanda domain servislerinin (oturum açma) ağ üzerinde hangi sunucular tarafından verildiğini bulmaya yarayan kritik bir altyapı bileşenidir. 

Dns manager da girdiğimiz de serverımız adı SERVEAD onun altında zonelarımız var  forward lookup zone ve reverse lookup zone da var bunlar da ileriye doğru sorgulamalar ve tersine doğru sorgulamalardır. 

<img width="1018" height="739" alt="image16" src="https://github.com/user-attachments/assets/d2d44c3e-3677-4eda-9961-fa322673268c" />


İçerisine baktığımız da domaine kayıt olmalarla bir takım kayıtlar da oluşmuş. Leo fiziksel makinemi öğrenmiş, desktop ile başlayan sanal makinemdeki windows 11’i öğrenmiş.

## Reverse Lookup Zone Açma

Reverse lookup zone sağ tıklayıp new dediğimiz de sihirbazla açabiliriz

<img width="500" height="395" alt="image19" src="https://github.com/user-attachments/assets/6578e111-7ceb-4c05-b610-dcf8ac0f8abb" />


* **Primary Zone:** Ana DNS zone’dur. Kayıtlar burada tutulur. A kayıtları, PTR kayıtları, SRV kayıtları.
* **Secondary Zone:** Başka DNS server’dan kopya çeker. Yedek DNS gibi bizim senaryomuz da yok. 
* **Stub Zone:** Sadece NS/SOA bilgisi tutar. 
* **Store the zone in Active Directory:** İşaretli olursa, DNS kayıtları AD içine kaydolur, Domain Controller’lar arasında replike olur, Güvenli dynamic update çalışır.

Daha sonraki seçenek ıpv4 için reserve lookup zone yaptığımızı seçeriz.

<img width="507" height="397" alt="image9" src="https://github.com/user-attachments/assets/4ea10399-6da4-47ad-b7e1-cd858044544c" />

Network ID mizi veriyoruz. Reserve lookup zone ismimizi de verdik

<img width="500" height="393" alt="image6" src="https://github.com/user-attachments/assets/750bf73e-b7b0-4f04-9417-e561aa7a964b" />



Dinamik DNS güncellemeleri bölümünde “Allow both nonsecure and secure dynamic updates” seçeneği  seçildi. Çünkü DHCP servisinin Ubuntu Server üzerinde çalıştırılmasıdır.Bu yapılandırma ile istemci cihazların DHCP üzerinden IP adresi aldıktan sonra DNS kayıtlarını otomatik olarak oluşturabilmesi sağlanmıştır. **Güvenli değildir ama lab ortamı için test edilmiştir. Normal de windows server üzerinde dhcp ve dns olması daha sağlıklıdır.**

Sağ tıklayıp PTR kaydı ya da CNAME oluşturabiliriz.


## DNS Sorgularını Loglama

Dns loglarını **serveradı>propesties>debug logging** diyerek ve bir de path belirterek açabiliriz. Ben “c:\users\administrator\desktop\dnslog.csv” csv formatı daha düzenli profesyonel olduğu için seçilmiştir.

<img width="395" height="465" alt="image7" src="https://github.com/user-attachments/assets/d51b8a39-14b0-4cf8-944c-d703f7751390" />

<img width="1016" height="135" alt="image12" src="https://github.com/user-attachments/assets/5edb593f-b3ee-47ad-8019-0d654298b940" />

trendyola sorgu attığımız da  log da böyle görüntülenmiştir.

## Test Aşaması

Kurduğumuz dns serverın, domainin çalışıp çalışmadığının yapıldığı test bölümüdür.

<img width="393" height="246" alt="image3" src="https://github.com/user-attachments/assets/e53fdb2c-ec94-4cf5-8845-f9ee6a625e00" />

clientımız da nslookup www.murat.local diye enterladığımız da  domani buluyor dns server ismi çözüyor ptr kaydı ile eklemiştik www olarak. Dns serverımız networkümüz de iyi bir şekilde çalışmaktadır.







