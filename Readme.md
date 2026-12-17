# Proyek Kunjungan Wisata Bali — dari Data Mentah sampai Dataset Final

**Identitas Praktikan**

* **Nama:** Herkulano Yorgi Novriandri Simuk
* **NIM:** 2501010203

**Informasi Mata Kuliah**

* **Mata Kuliah:** BIFP-243 Akuisisi dan Manajemen Data
* **Program Studi:** Informatika — INSTIKI
* **Dosen Pengampu:** Dr. I Gede Totok Suryawan, S.Kom., M.T. (`@igets.suryawan`)

> **Catatan Data:** Seluruh data dalam proyek ini merupakan data contoh fiktif untuk keperluan praktikum dan tidak memuat data pribadi.

---

## 1. Kondisi Awal & Struktur Direktori Proyek

Pada tahap awal, hanya folder `data/raw/` yang telah terisi data mentah (`READ-ONLY`). Folder lainnya akan terisi secara bertahap seiring eksekusi tiap notebook secara berurutan.

```text
Proyek_Kunjungan_Wisata_Bali/
├── data/
│   ├── raw/          # transaksi_wisata_raw_2026-12-11.csv (69 baris, kotor, READ-ONLY)
│   │                 # transaksi_wisata_raw_2026-12-11.provenance.json
│   │                 # event_budaya_latihan.csv (data latihan)
│   ├── interim/      # ← diisi oleh 08_cleaning.ipynb
│   ├── processed/    # ← diisi oleh 09_transformasi.ipynb
│   └── final/        # ← diisi oleh 10_dataset_final.ipynb & 11_sqlite.ipynb
├── docs/             # erd_contoh.png (+ dokumentasi yang dihasilkan notebook)
├── src/              # 01_skema.sql … 04_query_analitik.sql
├── notebooks/        # 08_cleaning → 09_transformasi → 10_dataset_final → 11_sqlite
├── reports/figures/  # visualisasi & grafik hasil analisis
└── logs/             # berkas log eksekusi

```

---

## 2. Alur & Urutan Eksekusi Pipeline

Jalankan notebook secara berurutan dari tahap 1 sampai 4 agar keluaran tiap tahap menjadi masukan yang valid untuk tahap berikutnya:

| No | Notebook | Masukan Utama | Keluaran Utama |
| --- | --- | --- | --- |
| **1** | `08_cleaning.ipynb` | `data/raw/transaksi_wisata_raw_2026-12-11.csv` | `data/interim/transaksi_bersih.csv` (60 baris), `docs/cleaning_log.csv` |
| **2** | `09_transformasi.ipynb` | `data/interim/transaksi_bersih.csv` | `data/processed/transaksi_transformed.csv` (26 kolom, *wide*/*long*), `docs/mapping_kategori.json`, `docs/scaler_params.json` |
| **3** | `10_dataset_final.ipynb` | `data/processed/transaksi_transformed.csv` | `data/final/dataset_kunjungan_wisata_v1.0.0.csv` & `v1.0.1.csv`, `docs/data_dictionary.csv`, `docs/metadata.json`, `docs/CHANGELOG.md` |
| **4** | `11_sqlite.ipynb` | `data/final/dataset_kunjungan_wisata_v1.0.1.csv` | `data/final/kunjungan_wisata.db`, `docs/hasil_uji_constraint.csv` |

Tiap notebook sudah menyertakan contoh output eksekusi sehingga hasil yang diperoleh dapat dicocokkan langsung.

---

## 3. Panduan Menjalankan Proyek

### A. Google Colab + Google Drive

1. Ekstrak berkas ZIP, lalu unggah folder `Proyek_Kunjungan_Wisata_Bali` ke Google Drive (misalnya di `My Drive/DAM/`).
2. Buka notebook di Drive dengan klik kanan → **Open with** → **Google Colaboratory**.
3. Pada sel **Langkah 0**, sesuaikan `FOLDER_PROYEK` dengan path proyek di Drive (contoh: `/content/drive/MyDrive/DAM/Proyek_Kunjungan_Wisata_Bali`), jalankan sel, dan izinkan akses Google Drive.
4. Jalankan sel-sel berikutnya secara berurutan; seluruh keluaran dan berkas tersimpan langsung ke Drive.

### B. Jupyter / Anaconda / VS Code (Lokal)

* Buka notebook langsung dari folder `notebooks/`.
* Sel **Langkah 0** khusus untuk Google Colab sehingga tidak berdampak saat dijalankan di lingkungan lokal.

---

## 4. Aturan & Standar Kerja

* **Integritas data mentah:** Berkas di dalam `data/raw/` bersifat `READ-ONLY`—tidak boleh diedit atau ditimpa, dan keasliannya diverifikasi melalui *checksum* pada berkas `provenance`.
* **Keamanan kredensial:** Dilarang menuliskan *API key*, *token*, maupun *password* di dalam notebook.
* **Konvensi penamaan berkas:** Gunakan huruf kecil dan garis bawah (*snake_case*), format tanggal `YYYY-MM-DD` untuk data mentah, serta format versi `vX.Y.Z` untuk dataset final.

---

Apakah kamu ingin menyusun dokumen ini menjadi berkas siap kumpul (seperti `README.md` atau laporan praktikum), atau melanjutkan ke penyesuaian skrip/notebook untuk **Tugas Pertemuan 11** dengan dataset UTS kamu?
