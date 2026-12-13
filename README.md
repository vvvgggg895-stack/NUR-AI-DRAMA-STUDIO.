# NUR AI DRAMA STUDIO

Web starter untuk produksi drama animasi 3D 16:9 dengan pilihan durasi 1 jam (360 adegan) atau 2 jam (720 adegan). Tiap adegan ditargetkan 10 detik.

## Penting: apa yang sudah dan belum otomatis
- Generator cerita dan bible karakter: menggunakan OpenAI API.
- Storyboard: dibuat bertahap dalam batch 12 adegan dan disimpan sebagai `outputs/<job-id>/storyboard.json`.
- Narasi/dialog: dibuat untuk tiap adegan; audio narasi dibuat melalui OpenAI TTS.
- Video: membutuhkan akun dan API penyedia video yang mendukung pembuatan klip 10 detik.
- Penggabungan MP4: FFmpeg menggabungkan klip video yang berhasil diunduh.
- Tanpa konfigurasi video provider, aplikasi tetap menghasilkan storyboard tetapi tidak membuat film MP4.
- Server menyimpan job di memori; jangan restart server saat produksi berjalan. Untuk produksi sungguhan, tambahkan database dan antrean job persisten.

## Instalasi
1. Install Node.js 20+ dan FFmpeg.
2. Ekstrak ZIP.
3. Jalankan `npm install`.
4. Salin `.env.example` menjadi `.env`, lalu isi `OPENAI_API_KEY`.
5. Jalankan `npm start`.
6. Buka `http://localhost:3000`.

## Integrasi penyedia video
Isi `VIDEO_API_URL` dan `VIDEO_API_KEY`. Adapter contoh di `server.js` mengharapkan kontrak:
- `POST {VIDEO_API_URL}/videos` dengan JSON `{ "prompt": "...", "duration_seconds": 10, "aspect_ratio": "16:9", "style": "3d" }`
- Balasan awal: `{ "job_id": "..." }` (atau `id`).
- `GET {VIDEO_API_URL}/videos/{job_id}` sampai balasan berisi `{ "status": "completed", "download_url": "https://..." }`.
- Status gagal dapat mengembalikan `{ "status": "failed", "error": "..." }`.

Setiap vendor video memiliki endpoint, parameter, durasi klip, dan skema respons berbeda. Ubah fungsi `generateVideo()` agar cocok dengan dokumentasi vendor yang dipilih. Jangan memasukkan API key ke browser.

## Perkiraan skala
1 jam = 360 klip 10 detik; 2 jam = 720 klip. Pembuatan video sepanjang ini dapat memakan biaya API besar dan waktu lama. Uji dahulu dengan batch kecil, atur batas concurrency, dan pantau pemakaian API.

## Catatan produksi
Starter ini belum memiliki login, billing, penyimpanan cloud, retry otomatis, database, moderasi prompt, atau pemulihan job setelah server restart. Untuk layanan publik, semua itu perlu ditambahkan. Penggabungan saat ini menggabungkan video; audio TTS tiap adegan disimpan terpisah dan belum dicampur ke video final. Tambahkan proses FFmpeg audio-mix sesuai kebutuhan sebelum dipakai produksi.
