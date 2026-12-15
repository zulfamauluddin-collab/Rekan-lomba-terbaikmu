# Rekan Kampus — Static Website

Versi HTML, CSS, dan JavaScript standar dari prototype Rekan Kampus. Project ini tidak memerlukan framework, bundler, atau proses build.

## Menjalankan secara lokal

Cara yang disarankan adalah membuka folder ini melalui server statis lokal:

```bash
python -m http.server 8000
```

Kemudian buka `http://localhost:8000`.

File `index.html` juga dapat dibuka langsung melalui browser, tetapi server lokal lebih representatif untuk menguji perilaku hosting.

## Struktur project

```text
rekan-kampus-static/
├── index.html
├── .nojekyll
├── README.md
├── assets/
│   ├── logo.webp
│   └── logo-original.png
├── css/
│   └── style.css
├── fonts/
│   └── plus-jakarta-sans.woff2
└── js/
    └── app.js
```

## Fitur prototype

- Beranda / landing page
- Pendaftaran profil demo
- Eksplorasi proyek dengan filter mode, kategori, dan skill
- Detail proyek, rincian tugas, anggota tim, dan formulir lamaran demo
- Direktori lomba
- Telusuri anggota dengan filter skill, pengalaman, dan pencarian
- Profil, status lamaran lokal, dan simulasi paket Pro
- Modal, toast, navigasi responsif, dan penyimpanan state menggunakan `localStorage`

## Deploy ke GitHub Pages

1. Buat repository GitHub bernama `rekan-kampus`.
2. Upload seluruh isi folder ini ke root repository (bukan folder pembungkusnya).
3. Pastikan `index.html` berada di root repository.
4. Buka **Settings → Pages**.
5. Pada **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
7. Tunggu workflow Pages selesai, kemudian buka URL yang ditampilkan di halaman Pages.

## Batasan yang perlu diketahui

Ini adalah prototype frontend statis. Login/pendaftaran, pengiriman lamaran, dan upgrade Pro hanya simulasi browser. Data demo disimpan di `localStorage` pada browser/perangkat yang digunakan. Tidak ada verifikasi email sungguhan, database bersama, backend, notifikasi pemilik tim, atau transaksi pembayaran. Jangan gunakan data pribadi nyata atau menganggap status demo sebagai bukti verifikasi kampus.

Untuk menjadikannya aplikasi produksi, sambungkan frontend ke backend dan database, implementasikan autentikasi serta verifikasi email, otorisasi server, pengelolaan lamaran, dan payment gateway.
