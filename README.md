# NEXTEL MULTIMEDIA — Live Event Timer System

Platform manajemen timer profesional untuk acara live.

## Struktur File

```
nextel-multimedia/
├── index.html        ← Halaman utama (pilih Enter Room / Join Code)
├── login.html        ← Halaman login
├── register.html     ← Halaman pendaftaran
├── rooms.html        ← Dashboard room (setelah login)
├── controller.html   ← Kontroler timer utama (full featured)
├── viewer.html       ← Viewer fullscreen (join via kode, tanpa login)
└── README.md
```

## Cara Penggunaan

### 1. Buka Langsung
Cukup buka `index.html` di browser. Semua halaman berjalan secara lokal (tidak perlu server).

### 2. Alur Pengguna

**Sebagai Operator/Controller:**
1. Buka `index.html`
2. Klik "Masuk ke Room" → isi email/password
3. Demo: gunakan `demo@nextel.id` / `demo123`
4. Pilih atau buat room baru
5. Klik "Buka Controller" → masuk ke halaman controller

**Sebagai Viewer (Join via Kode):**
1. Buka `index.html`
2. Masukkan kode room → klik "→"
3. Atau buka `viewer.html` langsung
4. Tidak perlu login!

### 3. Fitur Controller (`controller.html`)

| Fitur | Deskripsi |
|-------|-----------|
| ⏱ Timer | Countdown/countup dengan kontrol play/pause/reset |
| 🎬 Media Input | HDMI Capture, Kamera, Screen Share, Upload video/gambar |
| 🖥️ Output Display | Multi-monitor dengan toggle ON/OFF |
| 📤 Import Rundown | Upload Excel (.xlsx), CSV, PDF, JPG/PNG |
| 🔗 Output Links | URL untuk Controller, Operator, Viewer, Agenda, Moderator |
| ⌨️ Shortcuts | Space/←→/↑↓/F/B/W/R/Esc |

### 4. Keyboard Shortcuts

| Tombol | Fungsi |
|--------|--------|
| `Space` | Play / Pause |
| `← →` | Timer sebelumnya / berikutnya |
| `↑ ↓` | +1 menit / -1 menit |
| `F` | Fullscreen output |
| `B` | Blackout toggle |
| `W` | Flash effect |
| `R` | Reset timer aktif |
| `Esc` | Keluar fullscreen / tutup modal |

## Catatan Teknis

- Semua data disimpan di `localStorage` browser (tidak perlu backend/server)
- Import Excel membutuhkan koneksi internet (mengunduh library SheetJS dari CDN)
- Untuk produksi, ganti sistem auth dengan backend nyata
- Untuk sync multi-device, implementasikan WebSocket/Firebase

## Versi
v1.0.0 — NEXTEL MULTIMEDIA © 2025
