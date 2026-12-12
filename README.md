# netflix-content-analysis
Data cleaning (Python) &amp; interactive dashboard (Tableau) analyzing 8,803 Netflix titles (2008–2021).

# Netflix Content Catalog Analysis (Python + Tableau)

Analisis eksploratif dan pembuatan *interactive dashboard* terhadap **8.803 judul** di katalog Netflix (2008–2021) untuk mengidentifikasi tren pertumbuhan konten, kontribusi negara, dan segmentasi genre serta rating audiens.

🔗 **Interactive Dashboard:** [Lihat Dashboard di Tableau Public](https://public.tableau.com/views/DashboardNetflix_17970438791840/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

[dashboard_netflix.png]

---

## 🎯 Latar Belakang & Tujuan Bisnis
Sebagai bagian dari studi kasus *Data Analytics*, proyek ini bertujuan menjawab tiga pertanyaan utama bagi tim konten:
1. Bagaimana tren pertumbuhan katalog *Movie* dan *TV Show* dari tahun ke tahun?
2. Negara mana saja yang menjadi kontributor utama, dan bagaimana komposisi format kontennya?
3. Segmen usia (`rating`) dan genre apa yang paling mendominasi katalog saat ini?

---

## 🛠️ Tools & Alur Kerja
* **Python (`pandas`)** — Audit kualitas data, penanganan anomali, transformasi kolom, dan *export* data siap visualisasi.
* **Tableau Public** — Perancangan *interactive dashboard* dengan filter dinamis antar grafik.

---

## 🧹 Ringkasan Data Cleaning (Python)
Sebelum masuk ke Tableau, dataset mentah (`8.803 baris, 12 kolom`) dibersihkan dengan langkah berikut:
* **Pengecekan Duplikat:** Memastikan 0 duplikat pada `show_id` maupun `title`.
* **Perbaikan Anomali Pergeseran Kolom:** Menemukan dan memperbaiki 3 baris (`s5542`, `s5795`, `s5814`) di mana nilai durasi (`74 min`, `84 min`, `66 min`) salah masuk ke kolom `rating`.
* **Penanganan *Missing Values*:** Mengisi nilai kosong pada `director` (2.634), `cast` (824), dan `country` (831) dengan `"Unknown"`, serta `rating` (4) dengan `"Not Rated"` agar total 8.803 judul tetap utuh.
* **Parsing Tanggal & Durasi:** Mengonversi `date_added` ke format `datetime` untuk mengekstrak `year_added` dan `month_added` (10 baris tanpa `date_added` dikecualikan khusus pada grafik tren tahunan), serta memecah `duration` menjadi angka (`duration_num`) dan satuan (`duration_unit`).
* **Pencegahan *Double Counting*:** Mengekstrak `primary_country` dan `primary_genre` dari kolom multi-nilai agar agregasi di Tableau tetap akurat.

📂 *Lihat kode lengkapnya di file [`data_cleaning.ipynb`](data_cleaning.ipynb).*

---

## 📊 Temuan Utama (*Key Insights*)
* **Dominasi Film & Lonjakan 2016–2019:** Katalog terdiri dari **69,6% Movie (6.127 judul)** dan **30,4% TV Show (2.676 judul)**. Penambahan konten melonjak tajam sejak 2016 dan memuncak pada 2019 (~2.000 judul/tahun).
* **Pola Regional:** **United States** dan **India** memimpin jumlah konten dan didominasi format *Movie*, sedangkan **Japan** dan **South Korea** lebih unggul pada format *TV Show*.
* **Fokus Audiens Dewasa & Remaja:** Katalog paling padat berada di kategori **TV-MA** dan **TV-14**, dipimpin oleh genre **Dramas** (616 TV-MA, 427 TV-14), **Comedies** (399 TV-MA, 393 TV-14), dan **International TV Shows** (368 TV-MA, 319 TV-14).

---

## 💡 Rekomendasi Bisnis
1. **Perkuat Akuisisi *TV Show* Asia:** Manfaatkan kekuatan produksi serial dari Korea Selatan dan Jepang untuk menjaga retensi pelanggan.
2. **Ekspansi Segmen Keluarga:** Tingkatkan porsi konten ramah anak dan keluarga (*Children & Family*, rating `TV-Y`/`TV-G`) untuk menyeimbangkan kepadatan katalog dewasa (`TV-MA`).
