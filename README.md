# Portfolio Spreadsheet — Yusa · Bang Ucha Works

Halaman portfolio satu file (`index.html`) yang menampilkan hasil pekerjaan saya membangun **sistem berbasis Google Spreadsheet**. Setiap karya punya thumbnail yang bisa diklik dan langsung membuka spreadsheet aslinya.

## Tentang Saya

Saya **Yusa (Bang Ucha)**, berbasis di Denpasar, Bali. Saya membuat dashboard, sistem operasional, dan model prediksi di atas Google Sheets dan Excel: otomatis, rapi, dan langsung dipakai.

**Bidang yang dikuasai**

- Microsoft Excel (termasuk WPS Sheet)
- Google Spreadsheet
- Google Apps Script

## Karya

| # | Karya | Ringkasan |
|---|-------|-----------|
| 01 | [Kopi Keliling – Merchant Management System](https://docs.google.com/spreadsheets/d/1OWfYEKjvVtQnmNbLzpxxwsfF7FvZGuXPhSHoBseUR9A/edit?gid=0#gid=0) | Sistem 5 armada kopi keliling: penjualan harian, stok bahan baku, biaya, laba rugi otomatis, dashboard KPI, dan laporan PDF A4. |
| 02 | [Sistem Informasi Pergudangan](https://docs.google.com/spreadsheets/d/1olMZ0jx6uWi1yHYmBZv5ik8TcwIBgR-dp6K8W07XnzA/edit?gid=1644860881#gid=1644860881) | WMS berbasis spreadsheet: stok FIFO/FEFO, form scan barcode, denah rak, stock opname, laporan mutasi. |
| 03 | [EPL Match Forecast Lab](https://docs.google.com/spreadsheets/d/1EmIdwbG22HXB3XCUQBkBCSKg_CFN7J4NDbatfKIsrS4/edit?gid=602517807#gid=602517807) | Prediksi skor Premier League 2026/27 dengan Poisson + Dixon-Coles, evaluasi otomatis, sinkron data via Apps Script. |

## Fitur Halaman

- Tema gelap dengan aksen gradasi merah–oranye–kuning–biru; otomatis mengikuti mode terang/gelap perangkat
- Thumbnail 3D yang mengikuti kursor, seluruh kartu bisa diklik
- Tombol **Ayo Ngobrol** langsung membuka WhatsApp (`wa.me/6285606688426`)
- Responsif (desktop dan mobile) dan menghormati `prefers-reduced-motion`
- Satu file HTML tanpa build step; hanya font Google Fonts yang dimuat dari luar

## Struktur

```
.
├── index.html   # seluruh halaman (HTML + CSS + JS + thumbnail SVG)
└── README.md
```

## Menjalankan Lokal

Buka `index.html` langsung di browser, atau:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub, lalu unggah `index.html` dan `README.md`.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Situs aktif beberapa menit kemudian di `https://<username>.github.io/<nama-repo>/`.

## Kustomisasi

- **Nomor WhatsApp / pesan awal:** cari `wa.me/` di `index.html`.
- **Link spreadsheet:** cari `docs.google.com/spreadsheets`.
- **Warna:** ubah variabel `--g` (gradasi), `--bg`, `--ink` di bagian `:root`.
- **Thumbnail:** berupa SVG inline di dalam setiap kartu `.win`; ganti dengan `<img>` jika ingin memakai screenshot asli.

> Pastikan spreadsheet diatur *Anyone with the link can view* agar pengunjung bisa membukanya.

## Kontak

WhatsApp: [wa.me/6285606688426](https://wa.me/6285606688426) · Email: enamsatutiga@gmail.com
