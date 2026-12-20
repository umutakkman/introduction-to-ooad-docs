# Proje Kararları

Bu doküman, **Automated Gherkin and BDD Test Scenario Generator** projesi için alınan kararları, henüz verilmemiş kararları ve açık soruları takip eder.

Temel referans: [Automated Gherkin and BDD Test Scenario Generator.md](Automated%20Gherkin%20and%20BDD%20Test%20Scenario%20Generator.md)
Gereksinim dokümanı: [CSE443 - RAD_Template.docx](RAD%20Template/CSE443%20-%20RAD_Template.docx) (FR-1 – FR-38, NFR-1 – NFR-20)
Tasarım dokümanı: [CSE443 - SDD_Template.docx](SDD%20Template/CSE443%20-%20SDD_Template.docx) (teslim: 2026-12-20 23:59)
Örnek girdi: [Jira Backlog Örneği.csv](Jira%20Backlog%20%C3%96rne%C4%9Fi.csv)

- Son güncelleme: 2026-12-14
- Durum etiketleri: **Kesinleşti**, **Kısmen karar verildi**, **Karar bekliyor**, **Onay bekliyor** (toplantıda cevaplanmadı, öneri geçici olarak uygulandı)

---

## 1. Kararlar Özeti

| ID | Konu | Karar | Durum |
|----|------|-------|-------|
| D-01 | Programlama dili | Java | Kesinleşti |
| D-02 | Kullanıcı arayüzü | Web uygulaması | Kesinleşti |
| D-03 | Girdi kaynağı | Jira CSV'de **Issue Type** ve **Summary** sütunları zorunlu, **Issue key** opsiyonel. Summary, "As a…" ya da EARS kalıbında olabilir. CSV kütüphanesi ve format tespiti öneri olarak uygulandı | Kısmen karar verildi |
| D-04 | Yapay zeka entegrasyonu | Üretilen senaryoları doğrulayan opsiyonel AI bileşeni, varsayılan kapalı. Sağlayıcı dışarıdan, ucuz ya da ücretsiz ama kullanım limitli bir API | Kısmen karar verildi |
| D-05 | Veri saklama ve kullanıcı sistemi | SQLite, ORM (JPA/Hibernate), e-posta ve şifre ile login, tuzlu SHA-256, kullanıcı geçmişi | Kesinleşti (oturum yöntemi onay bekliyor) |
| D-06 | Spesifikasyon bağlılığı | Referans dokümandaki gereksinimlere ve tasarım kalıplarına sadık kalınacak | Kesinleşti |
| D-07 | Kalite hedefleri (NFR) | Nonfunctional requirement'lar öğrenci demosu seviyesinde tutulacak | Kesinleşti |
| D-08 | Feature ve `.feature` dosyası | Her user story için bir Feature, her Feature için bir `.feature` dosyası (bir dosyada yalnızca bir Feature olabilir) | Kesinleşti |
| D-09 | Use case izlenebilirliği | Her use case bir ya da daha fazla FR'ye bağlanır (ödev şartı). RAD'de 3.4.2 ve Bölüm 6'da tablo olarak verilir | Kesinleşti |
| D-10 | Framework ve arayüz teknolojisi | Spring Boot, sunucu tarafında Thymeleaf sayfaları | Kesinleşti |
| D-11 | Çalışma ortamı ve eşzamanlılık | Demo kendi bilgisayarımızda çalışacak. Eşzamanlılık bir hedef değil | Kesinleşti |
| D-12 | AST ve işleme zinciri | AST için ayrı node sınıfları eklenecek. Zincir adımlarının adları onay bekliyor | Kısmen karar verildi |
| D-13 | Araçlar | Maven, Java 21, JUnit 5 | Onay bekliyor |
| D-14 | Kod deposu | Kod için ayrı bir repo açılacak | Kesinleşti |
| D-15 | Dışa aktarma | Birden fazla `.feature` dosyası tek ZIP, tek dosya doğrudan indirilir | Kesinleşti |

---

## 2. Kararların Detayı

### D-01: Programlama Dili

- **Karar:** Proje Java ile geliştirilecek (RAD: NFR-11).
- **Durum:** Kesinleşti.
- **Etkisi:** Derleme aracı, bağımlılık yönetimi ve test çatısı için Java ekosistemi kullanılacak. Araçlar için bkz. D-10 ve D-13.

---

### D-02: Kullanıcı Arayüzü

- **Karar:** Web uygulaması (2026-12-14). Teknoloji için bkz. D-10.
- **Durum:** Kesinleşti.
- **Notlar:**
  - RAD'deki gereksinimler (FR, NFR) arayüzden bağımsız yazıldı, değişiklik gerektirmiyor.
  - RAD 3.4.5'teki arayüz taslaklarının web arayüzüyle uyumlu olup olmadığı kontrol edilmeli.

---

### D-03: Girdi Kaynağı (Jira CSV)

- **Karar:** Girdi olarak bir Jira CSV dosyası alınacak. Sistem bu dosyadan üç sütunu okuyacak, bunlardan ikisi zorunlu, biri opsiyonel:
  - **Issue key (opsiyonel):** Örneğin `KAN-10`. Varsa üretilen senaryoların kaynak user story'sini dışa aktarılan `.feature` dosyalarında izlenebilir kılmak için tag olarak kullanılır (örn. `@KAN-10`). Sütun yoksa sistem yine çalışır ve kaynak user story'nin Summary metni, dışa aktarılan `.feature` dosyasında yorum satırı olarak (`# Source: <Summary>`) belirtilir (FR-8, FR-30, FR-31).
  - **Issue Type (zorunlu):** Hangi satırların user story olduğunu belirler (FR-9).
  - **Summary (zorunlu):** Requirement metnini içerir ve parse edilecek kısım budur. Metin iki formattan birinde olabilir: user story kalıbı ("As a [role] I want [capability] so that [benefit]") veya EARS kalıbı ("The system shall…", "When [trigger], the system shall…" vb.).
- **Terminoloji:** "User story" Jira'daki **Story** issue tipini ifade eder. Bu öğenin Summary metninin formatı (user story kalıbı ya da EARS) ayrı bir kavramdır. Genel girdi birimi için "requirement" terimi kullanılır.
- **CSV biçimi (NFR-14):** Alanlar virgülle ayrılır, metin alanları çift tırnak içinde olabilir, kodlama UTF-8'dir. Örnek dosya doğrulandı: geçerli UTF-8, BOM yok.
- **İşleme kuralları** (RAD'deki FR'lerden):
  - Issue Type'ı "Story" olmayan öğeler (Epic dahil) senaryo üretiminden hariç tutulur (FR-10). Epic'ler Feature adı olarak kullanılmaz, çünkü export'ta Story-Epic bağlantısı yok.
  - Summary'de "so that" bölümü yoksa uyarı verilir ve story işlenmeye devam edilir (FR-19).
  - Summary ne user story kalıbına ne de EARS'a uyuyorsa "unsupported" olarak işaretlenir ve kullanıcıya raporlanır (FR-16). İngilizce olmayan Summary'ler de bu kapsama girer.
  - Description sütunu ilk sürümde kullanılmaz. User story metni yalnızca Summary'den alınır.
  - Bir story işlenemezse dosyanın geri kalanı işlenmeye devam eder (NFR-3).
- **İzlenebilirlik (traceability):** Her üretilen senaryo, sistem içinde kaynak user story'ye bağlanır (FR-26). Bu bağlantı, import kaydındaki satıra iç referans olarak tutulur. Böylece Summary tekrar etse ya da Jira'da sonradan değişse bile her import kendi kaydını korur. Issue key, bu iç bağlantıyı dışa aktarılan dosyalara taşımak için kullanılır.
- **CSV okuma:** Apache Commons CSV. Tırnak içindeki çok satırlı alanları doğru okur (onay bekliyor, bkz. A-18).
- **Format tespiti:** Kalıp eşleştirme. İki kalıba da uymayan Summary "unsupported" olarak raporlanır (onay bekliyor, bkz. A-18).
- **Durum:** Kısmen karar verildi. Sütunlar, CSV biçimi ve işleme kuralları belirlendi. CSV kütüphanesi ve format tespiti onay bekliyor.
- **Örnek CSV'den gözlemler** (`Jira Backlog Örneği.csv`):
  - Toplam 16 satır: 3 **Epic** (UI, Shopping Cart, Checkout and Payment) ve 13 **Story** (KAN-10 – KAN-22). Her satırda **Issue key** dolu (KAN-7 – KAN-22).
  - Tüm Story'lerin **Summary** alanı, "As a [role] I want [capability] so that [benefit]." kalıbına yakın. Bununla birlikte 13 Story'nin 2'sinde (KAN-10, KAN-11) "so that" cümlesi yok. Örnekte henüz EARS formatında bir satır yok.
  - **Description** sütunu örnekte tüm satırlarda boş.
  - Export'ta **Parent / Epic bağlantısı** sütunu yok. Story'ler hangi Epic'e ait, bu dosyadan anlaşılamıyor.
  - Dosyanın sonunda boş bir satır var. Parser bunu hata olarak değil, boş satır olarak ele almalı.
- **Referans:** Spesifikasyondaki "Requirement Input" ve "Requirement Parsing" bölümleri. Spesifikasyon iki format ister: EARS tabanlı requirement'lar ve standart user story formatı. Jira Summary'leri ikisini de içerebilir.
- **Olası parser yapısı:** Spesifikasyonun Adapter yaklaşımına uygun olarak her format için ayrı parser ve adapter (spesifikasyondaki örnek adlarla `UserStoryAdapter` ve `EARSRequirementAdapter`). Jira CSV okuma işi bunlardan ayrı tutulur. Bu, D-06 ile uyumlu.
- **Format ayrımı:** Summary'nin hangi formatta olduğunun nasıl belirleneceği (örneğin "As a" ile başlıyorsa user story, "shall" içeriyorsa EARS) için D-03'teki kalıp eşleştirme yöntemi uygulanır.

---

### D-04: Yapay Zeka Entegrasyonu

- **Karar:** Projeye küçük bir yapay zeka bileşeni gömülecek. Bu, spesifikasyonun "Extensibility" (3.11) bölümündeki "AI-assisted requirement interpretation" ve "Scenario quality analysis" genişletmelerinden biridir.
- **Kullanım alanı:** Üretilen Gherkin senaryolarının içeriğini doğrulamak. Yapay zeka, senaryo üretim hattının **ana parçası değildir**. Üretilen metni kontrol eden isteğe bağlı bir adımdır (FR-37).
- **Sağlayıcı:** Dışarıdan, ucuz ya da ücretsiz ama kullanım limitli bir API kullanılacak. Hangi sağlayıcı olduğu henüz seçilmedi (bkz. A-06).
- **Durum:** Kısmen karar verildi. Kullanım alanı ve sağlayıcı türü belli, sağlayıcının kendisi açık.
- **Tasarım ilkeleri:**
  - AI bileşeni tek bir arayüz (interface) arkasında tutulacak. Böylece model ya da sağlayıcı değiştirilebilir (NFR-16).
  - AI varsayılan yapılandırmada **kapalıdır** (NFR-18). Kapalıyken AI bileşenine hiçbir veri gönderilmez (NFR-20).
  - AI bileşeni kullanılamıyorsa ya da hata verirse üretim AI doğrulaması olmadan tamamlanır ve kullanıcı bilgilendirilir (FR-38).
  - Yapay zeka çıktısı, kural tabanlı doğrulamanın yerine geçmez. Ek bir kalite katmanı olarak çalışır.
  - Kullanım limiti aşılırsa bu durum "AI kullanılamıyor" gibi ele alınır (FR-38).
  - API anahtarı repoya konmaz, yerel yapılandırmadan okunur.
  - Sağlayıcı seçilirken gönderilen verinin nasıl kullanıldığına bakılmalı.

---

### D-05: Veri Saklama ve Kullanıcı Sistemi

- **Karar:** Veriler bir veritabanında kalıcı olarak saklanacak. Uygulamaya bir login sistemi eklenecek ve kullanıcıların geçmiş (history) kayıtları takip edilecek (FR-33 – FR-36).
- **Veritabanı:** **SQLite**. Ayrı bir sunucu gerektirmeyen, gömülü ilişkisel veritabanı (NFR-12).
- **Erişim katmanı:** ORM, JPA/Hibernate. SQLite için Hibernate'in community dialect paketi (`hibernate-community-dialects`) gerekir.
- **Kullanıcı sistemi:**
  - Kullanıcı e-posta adresi ve şifre ile kayıt olur (FR-1, FR-2).
  - Şifreler yalnızca hash'li saklanır (NFR-6). Algoritma: **SHA-256**, her kullanıcı için rastgele tuz (salt) ile.
  - Not: Tek turlu SHA-256 hızlı olduğu için kaba kuvvete karşı zayıftır. Daha güvenli seçenek, Java'da hazır gelen PBKDF2-HMAC-SHA256.
  - Oturum: sunucu tarafında session, tarayıcıda cookie (onay bekliyor, bkz. A-18).
  - Kişisel veri olarak yalnızca e-posta adresi ve şifre hash'i saklanır (NFR-19).
  - Bir kullanıcının geçmişi başka kullanıcıya gösterilmez (FR-36). Geçmiş, uygulama yeniden başlatıldığında korunur (NFR-5).
- **Saklanacak veriler (spesifikasyondan):** Requirement'lar, requirement formatı, parse edilmiş temsil (AST), üretilen feature'lar, senaryolar ve üretim meta verisi. Requirement ile senaryo arasındaki ilişki açıkça modellenecek. Issue key (varsa) requirement kaydıyla birlikte saklanır.
- **Durum:** Kesinleşti (oturum yöntemi onay bekliyor). Tablo şeması SDD 3.4'te.
- **Kapsam notu:** Spesifikasyon, veritabanını basit bir uygulama için "optional", geçmiş tutulacaksa "recommended" olarak tanımlar. Bu proje geçmiş tuttuğu için veritabanı kullanılacak.

---

### D-06: Spesifikasyon Bağlılığı

- **Karar:** Referans dokümandaki gereksinimler esas alınacak. Projenin kapsamı ve tasarımı bu dokümana sadık kalacak.
- **Zorunlu tasarım kalıpları (spesifikasyondan, RAD: NFR-13):**
  - **Chain of Responsibility:** Doğrulama ve işleme adımları için (Syntax Validator → Tokenizer → Structural Validator → AST Builder → Scenario Builder).
  - **Adapter:** Girdi formatlarını ortak bir `RequirementModel`'e çevirmek için.
  - **Builder:** Karmaşık `GherkinScenario` nesnelerini oluşturmak için.
  - Yukarıdaki zincir adları proje tanımında örnek olarak verilir. SDD'deki zincir farklı adımlar kullanıyor (bkz. D-12).
- **Zorunlu katman ayrımı (RAD: NFR-10):** Arayüz, requirement işleme hattı, alan modeli (domain), senaryo üretimi ve Gherkin formatlayıcı birbirinden ayrı tutulacak.
- **Durum:** Kesinleşti.

---

### D-07: Kalite Hedefleri (NFR)

- **Karar:** RAD'deki nonfunctional requirement'lar (NFR-1 – NFR-20) öğrenci demosu seviyesinde tutulacak. Hedef değerler gerçekçi ve zorlamayan düzeyde belirlendi.
- **Belirlenen hedefler:**
  - **Performans:** 100 öğeye kadar bir CSV dosyası, AI doğrulaması hariç 10 saniye içinde işlenir (NFR-7).
  - **Kullanılabilirlik:** Giriş yapmış kullanıcı en fazla üç eylemle CSV yükleyip sonucu görür (NFR-1). Arayüz metinleri İngilizcedir (NFR-2).
  - **Güvenilirlik:** Bir story'nin hatası dosyanın geri kalanını durdurmaz (NFR-3). Beklenmeyen hata durumunda uygulama kullanılabilir kalır (NFR-4).
  - **Genişletilebilirlik:** Yeni requirement formatı, yeni parser ve adapter yazılarak eklenir (NFR-8). Yeni doğrulama kuralı mevcut kuralları değiştirmeden eklenir (NFR-9).
  - **Teslim:** Sistem, kaynak kodu, dokümantasyonu ve build/çalıştırma talimatlarını içeren bir GitHub reposu olarak teslim edilir (NFR-17).
- **Kapsam dışı bırakılanlar:** Eşzamanlı kullanıcı sayısı hedefi, erişilebilirlik standartları (WCAG), çoklu dil desteği, yüksek erişilebilirlik (uptime) hedefleri.
- **Durum:** Kesinleşti. Hedef değerler ilerleyen aşamalarda gözden geçirilebilir.

---

### D-08: Feature ve `.feature` Dosyası

- **Karar:** Her user story için **bir Feature** oluşturulur ve her Feature **ayrı bir `.feature` dosyasına** aktarılır (RAD: FR-24, FR-29, NFR-15).
- **Gerekçe:** Gherkin referansına göre bir `.feature` dosyasında yalnızca tek bir `Feature` olabilir ("You can only have a single `Feature` in a `.feature` file"). Birden fazla Feature içeren dosyayı standart Gherkin parser'ı reddeder. Bu, SC-2'yi (her dosya parser'dan geçer) doğrudan etkiler.
- **Etkisi:**
  - Nesne modeli ve Sequence-2 zaten hikâye başına Feature oluşturuyordu, diyagramlarda değişiklik gerekmedi. `UserStory` — `Feature` çokluğu `0..1` olmalı (unsupported ve invalid hikâyelerin Feature'ı yok).
  - "Tümünü dışa aktar" birden fazla dosya üretir. Birden fazla dosya tek bir ZIP olarak sunulur (bkz. D-15).
  - Issue key etiketi (`@KAN-10`) ve Summary yorum satırı (`# Source: …`) dosya içinde kalır (FR-30, FR-31). Her dosya tek hikâyeye ait olduğu için izlenebilirlik daha net.
  - Epic adı Feature adı olarak kullanılmaz (bkz. Kapsam Dışı). Feature adı hikâyeden türetilir.
- **Given/When/Then eşlemesi (RAD 3.2.5):** Precondition → Given, trigger (EARS) ya da capability (user story kalıbı) → When, system response ya da capability'nin beklenen sonucu → Then. User story kalıbında açık bir precondition yoktur, Given adımları role ve capability'den türetilir. FR-24 bu yüzden "precondition tanımlıysa **ya da gereksinimden türetilebiliyorsa**" der.
- **Durum:** Kesinleşti.

---

### D-09: Use Case İzlenebilirliği

- **Karar:** Her use case, bir ya da daha fazla fonksiyonel gereksinime bağlanır. Ödev PDF'i: "each use case should link to one or more functional requirements".
- **Uygulama:** RAD 3.4.2'de use case tablosu (ID, ad, aktörler, açıklama, FR'ler) ve Bölüm 6'da "Use case → Functional requirements" tablosu. UC-1 – UC-10, FR-1 – FR-38'in tamamını kapsar. Use case diyagramındaki oval'lara aynı UC numaraları yazılmalı.
- **Durum:** Kesinleşti.

---

### D-10: Framework ve Arayüz Teknolojisi

- **Karar:** Spring Boot. Ekranlar sunucu tarafında Thymeleaf ile üretilecek, ayrı bir frontend uygulaması olmayacak.
- **Durum:** Kesinleşti.

---

### D-11: Çalışma Ortamı ve Eşzamanlılık

- **Karar:** Demo için uygulama kendi bilgisayarımızda çalışacak. Eşzamanlılık (concurrency) bir hedef değil. Birden fazla kayıtlı kullanıcı olabilir, ancak aynı anda yoğun kullanım için ek bir mekanizma tasarlanmayacak.
- **Durum:** Kesinleşti.

---

### D-12: AST ve İşleme Zinciri

- **Karar (AST):** Ayrı syntax-node sınıfları eklenecek: kök `Requirement`, soyut `RequirementNode` ve alt sınıfları `Actor`, `Action`, `Condition`, `Trigger`, `Outcome` (proje tanımı, "Requirement Abstract Syntax Tree"). Ayrı tablo açılmaz, node değerleri `requirements` tablosunun sütunlarında saklanır.
- **Zincir adımları:** Parsing → RequiredElements → Benefit → Generation. Proje tanımındaki adlar (Syntax Validator → Tokenizer → Structural Validator → AST Builder → Scenario Builder) örnek olarak verildiği için kullanılmadı (onay bekliyor, bkz. A-18).
- **Durum:** Kısmen karar verildi.

---

### D-13: Araçlar

- **Karar:** Derleme aracı Maven, Java sürümü 21, test aracı JUnit 5.
- **Durum:** Onay bekliyor (bkz. A-18).

---

### D-14: Kod Deposu

- **Karar:** Kaynak kod için ayrı bir repo açılacak.
- **Not:** NFR-17, teslim edilen reponun kaynak kodu, dokümantasyonu ve build/çalıştırma talimatlarını içermesini ister. Kod reposuna dokümanlar ya da dokümanların bağlantısı eklenmeli.
- **Durum:** Kesinleşti.

---

### D-15: Dışa Aktarma

- **Karar:** Birden fazla hikâyenin `.feature` dosyaları tek bir ZIP olarak sunulur, tek hikâyenin dosyası doğrudan indirilir (RAD: FR-29).
- **Durum:** Kesinleşti.

---

## 3. Açık Sorular

Bu liste, karar verildikçe ilgili kararlara taşınacak ve buradan kaldırılacaktır. Kaldırılan ID'ler yeniden kullanılmaz.

| ID | Soru | İlgili karar | Öneri |
|----|------|--------------|-------|
| A-06 | Hangi AI sağlayıcısı kullanılacak? (Dışarıdan, ucuz ya da ücretsiz, limitli olacağı belli.) | D-04 | Sağlayıcı arayüzün arkasında kalır, seçim kodlama aşamasına bırakılabilir |
| A-17 | Alternatif senaryolar (FR-25) hangi kurallarla çıkarılacak? | D-12 | "If…then", "unless", "only if" gibi ifadeler için kural tabanlı bir liste |
| A-18 | Cevaplanmayan ve öneri olarak uygulanan maddeler onaylanıyor mu? Sunucu tarafında session ve cookie, Apache Commons CSV, kalıp eşleştirme, mevcut zincir adları, Maven, Java 21, JUnit 5 | D-03, D-05, D-12, D-13 | Onaylanması |
| A-19 | SDD'deki 12 subsystem, 5 katman, sınıf adları ve design goal sırası onaylanıyor mu? | - | Onaylanması |
| A-20 | SDD Word ve PDF olarak mı teslim edilecek? Kalan işler (draw.io dışa aktarma, son okuma, push) kimde? | - | İkisi birden |

---

## 4. Kapsam Dışı (Şimdilik)

- Spesifikasyondaki diğer genişletme önerileri (Other BDD formats, alternative test-generation targets, scenario quality analysis) ilk sürüme dahil değildir.
- Birden fazla kullanıcı için rol tabanlı yetkilendirme.
- User story kalıbı ve EARS dışındaki girdi formatları.
- Jira Description sütununun parse edilmesi.
- Epic'lerin Feature adı olarak kullanılması (Story-Epic bağlantısı export'ta bulunmadığı için).
- İngilizce dışındaki Summary'lerin işlenmesi. Bunlar "unsupported" olarak raporlanır.

---

## 5. Bu Dokümanın Güncellenme Kuralı

- Bir karar verildiğinde ilgili bölümün **Durum** alanı güncellenir ve **Açık Sorular** tablosundan ilgili madde kaldırılır.
- Her güncelleme, aşağıdaki Değişiklik Günlüğü'ne bir satır olarak eklenir.
- Her değişiklik, ayrı bir commit ile GitHub'a gönderilir (örn. `Karar güncellemesi: A-01 web seçildi`).

### Değişiklik Günlüğü

| Tarih | Değişiklik |
|-------|------------|
| 2026-10-24 | İlk sürüm. D-01 ile D-06 arasındaki kararlar ve açık sorular eklendi. |
| 2026-10-24 | D-03 güncellendi: Summary hem user story kalıbında hem EARS kalıbında olabilir, EARS desteklenecek. Terminoloji eklendi ("user story" = Jira Story issue tipi, "requirement" = genel girdi birimi). A-09 karara bağlandığı için kaldırıldı, A-15 eklendi. |
| 2026-10-24 | D-03 güncellendi: girdi sütunları Issue Type ve Summary olarak belirlendi. Örnek CSV'den gözlemler eklendi. A-03 karara bağlandığı için kaldırıldı. A-11 – A-14 eklendi, A-04 ve A-09 güncellendi. |
| 2026-10-26 | D-03 güncellendi: Issue key opsiyonel üçüncü sütun olarak eklendi, dışa aktarılan dosyalarda tag olarak kullanılacak. İç izlenebilirlik (senaryo → kaynak satır) açıklandı. D-05'e Issue key'in saklanması eklendi. |
| 2026-10-26 | D-03 güncellendi: Issue key yoksa kaynak Summary, dışa aktarılan dosyada yorum satırı olarak belirtilecek. A-16 karara bağlandığı için kaldırıldı. |
| 2026-10-26 | RAD'de 3.2 (FR-1 – FR-38) ve 3.3 (NFR-1 – NFR-20) yazıldığı için karar dokümanı RAD'le hizalandı. D-03'e CSV biçimi (UTF-8) ve işleme kuralları, D-04'e varsayılan kapalı AI, D-05'e kullanıcı sistemi kuralları eklendi. D-07 (kalite hedefleri) eklendi. A-04, A-11, A-12, A-14 karara bağlandığı için kaldırıldı. A-06, A-07, A-10, A-13 daraltıldı. Kapsam dışı listesi genişletildi. |
| 2026-10-28 | D-08 eklendi: her user story için bir Feature, her Feature için bir `.feature` dosyası (Gherkin'de dosya başına tek Feature). FR-24, FR-29, NFR-15 ve S-5 buna göre değişti, Given/When/Then eşlemesi RAD 3.2.5'e eklendi. A-10 güncellendi (çoklu dosya sunumu). D-09 eklendi: use case → FR izlenebilirlik tabloları (RAD 3.4.2 ve Bölüm 6). |
| 2026-12-14 | Toplantı kararları işlendi: web (D-02), SQLite, ORM ve SHA-256 (D-05), dışarıdan limitli AI API (D-04). D-10 – D-15 eklendi. A-01, A-02, A-05, A-07, A-08, A-10, A-13, A-15 kaldırıldı (bir kısmı öneri olarak uygulandı, bkz. A-18). A-17 – A-20 eklendi. RAD bağlantısı düzeltildi. |
