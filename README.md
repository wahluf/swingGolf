# Coach Golf

Pilih rekaman ayunan di ponsel atau komputer. Aplikasi akan memperkirakan awal ayunan, puncak dan kontak, menggambar jejak kepala stik sepanjang bagian yang terdeteksi, serta menghitung tempo dan menyarankan satu fokus latihan.

Semua kode, tampilan, font dan simulasi contoh sudah ada di `index.html`. Anda cukup memasang satu file tersebut. Aplikasi tidak memerlukan instalasi paket, akun pengguna, API key, model AI atau server pemrosesan video.

## Pasang di GitHub Pages

1. Ekstrak ZIP di perangkat Anda. Buka GitHub dan buat repositori publik baru, misalnya `coach-golf`. Untuk memakai alamat utama akun, beri nama repositori `NAMA-AKUN.github.io`. Ganti `NAMA-AKUN` dengan nama pengguna GitHub Anda.
2. Unggah `index.html` ke direktori utama repositori melalui **Add file → Upload files** atau tautan unggah di repositori kosong. Pastikan nama file tetap `index.html`. Simpan perubahan dengan **Commit changes** ke cabang `main`. Jika repositori sudah berisi situs lain, gunakan repositori baru agar situs lama tetap utuh.
3. Di repositori tersebut, buka **Settings → Pages → Build and deployment**. Pada **Source**, pilih **Deploy from a branch**. Pilih cabang **main**, folder **/ (root)**, lalu **Save**. Jika nama cabang Anda berbeda, pilih cabang yang berisi `index.html`.
4. Setelah proses publikasi selesai, buka **Visit site** dari pengaturan Pages. Untuk repositori `coach-golf`, alamat umumnya `https://NAMA-AKUN.github.io/coach-golf/`. Untuk repositori akun, alamatnya `https://NAMA-AKUN.github.io/`.
5. Buka alamat situs di Safari atau Chrome. Tekan **Coba video contoh** untuk menguji sebelum memilih video sendiri.

Cukup unggah `index.html`. README ini boleh disertakan sebagai panduan. Simpan rekaman pribadi dan hasil analisis di perangkat Anda. File yang dimasukkan ke repositori publik bisa diakses orang lain.

Panduan GitHub untuk [membuat situs](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) dan [memilih sumber publikasi](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Rekam dan analisis

- Posisikan kamera diam setinggi tangan ketika bersiap. Rekam dari depan tegak lurus arah target, atau dari belakang sejajar tangan ke arah target. Pastikan kaki, bola dan seluruh stik masuk bingkai. Gunakan pencahayaan terang dan latar yang tidak ramai.
- Gunakan klip satu ayunan selama 4–10 detik pada kecepatan asli, terutama MP4 H.264. Sisakan satu detik sebelum memulai dan dua detik setelahnya. MOV, HEVC atau WebM bergantung pada dukungan pemutar di perangkat. Bila video gagal dibaca, ekspor ulang ke MP4 H.264.
- Tekan **Pilih video**. Biarkan tab aktif. Aplikasi memindai hingga 12 detik per bagian dan menampilkan maksimal lima kandidat ayunan. Untuk klip panjang, ubah waktu mulai lalu pilih **Analisis bagian ini**. Simpan hasil sebelumnya jika ingin menyimpannya.
- Putar ulang pada 0,25×. Hijau menandai ayun naik, jingga menandai ayun turun dan merah muda menandai lanjutan. Ketuk **Awal**, **Puncak** atau **Kontak** di bawah cuplikan untuk memeriksa waktunya.
- Buka **Detail pukulan** dan pilih stik, sudut kamera, hasil bola yang Anda amati serta kecepatan rekaman. Pilihan ini membantu menyesuaikan latihan. Bila beberapa ayunan terdeteksi, masing-masing mempunyai pengaturan sendiri. Untuk membandingkan rasio, pilih stik, sudut kamera dan kecepatan yang sama pada masing-masing ayunan. Bandingkan hanya jenis pukulan dan target yang sama.

## Membaca hasil dan memperbaiki titik

**Cakupan jejak** menghitung sampel yang memuat titik. Angka besar belum menjamin posisi titik akurat. Garis terputus saat titik hilang atau jarak antartitik terlalu jauh. Klik **Cek celah terpanjang** bila muncul. Gerakan kamera, blur, bayangan, tubuh yang menutupi stik, pakaian kontras dan stik yang keluar dari layar bisa menyebabkan titik salah atau hilang.

**Koreksi waktu & jejak** memungkinkan Anda menggeser video, melangkah per sampel dan mengatur ulang waktu fase. Gunakan gerak awal yang berlanjut, saat stik berbalik di puncak, dan sampel terakhir sebelum bola dipukul. Jika pengukuran otomatis meragukan, tetapkan ketiganya. Untuk mengoreksi jejak, centang opsi penandaan, lalu ketuk kepala stik yang terlihat pada video. Ulangi pada sampel lain. Hapus titik yang keliru dengan **Hapus titik ini**. **Pulihkan otomatis** mengembalikan hasil awal dan menghapus koreksi pada ayunan terpilih.

**Ukur postur dari video** memakai titik manual. Pilih sudut di **Detail pukulan** terlebih dahulu. Dari depan, tandai tengah kepala pada dua waktu untuk menghitung perpindahan bersih dalam piksel. Dari belakang dengan kamera datar, tandai bahu dan pinggul untuk kemiringan badan terhadap vertikal. Untuk tekukan lutut gunakan pinggul, lutut dan mata kaki di sisi yang sama. Lewati titik yang tertutup. Hasil adalah proyeksi 2D.

## Cara kerja

Mesin JavaScript lokal membandingkan piksel antarsampel, mencari garis tipis bergerak yang mungkin merupakan batang stik, lalu menilai kedua ujungnya dengan mempertimbangkan bentuk, arah, dan kesinambungan gerak. Audio singkat yang berdekatan dengan puncak gerakan dapat membantu memperkirakan kontak jika browser berhasil membaca suaranya. Simulasi contoh melewati mesin analisis yang sama dengan video yang dipilih pengguna.

- Gambar dianalisis pada 30 sampel per detik dengan sisi panjang 480 piksel. Sampel dapat berulang pada video yang direkam dengan laju lebih rendah. Ketelitian waktu tergantung kualitas video dan bisa meleset lebih dari satu sampel.
- Tempo adalah durasi dari awal sampai puncak dibagi durasi dari puncak sampai tengah rentang kontak. Waktu yang tertera pada cuplikan mengikuti video. Pada perlambatan konstan, pilih faktornya untuk mengoreksi durasi. Bila faktornya tidak diketahui, hanya rasio yang ditampilkan. Untuk laju yang berubah di tengah ayunan, pilih **Berubah-ubah** agar angka tempo disembunyikan. Kecepatan pemutaran di bawah video hanya memengaruhi tayangan ulang dan ekspor.
- Aturan latihan menggunakan informasi yang tersedia untuk memilih satu fokus, arahan singkat, jumlah pengulangan dan cara mengecek hasil. Uji pada beberapa pukulan. Deteksi terutama ditujukan untuk ayunan penuh. Putt, pukulan pendek dan tayangan ulang dalam satu video bisa memerlukan pemeriksaan manual.
- Aplikasi tidak menyimpulkan hasil bola, sudut muka stik, tekanan kaki, rotasi pinggul 3D, kecepatan kepala stik, spin, jarak terbang atau urutan kontak bola dan tanah dari satu rekaman biasa.

## Simpan dan privasi

Pilih **Simpan** untuk mengekspor cuplikan PNG, data JSON, laporan melalui menu cetak atau video berjejak tanpa suara. Ekspor video memakai MP4 atau WebM sesuai dukungan browser, mengikuti kecepatan pemutaran yang dipilih. Biarkan tab aktif hingga selesai. Bila tombol video tidak tersedia, gunakan PNG, JSON atau cetak ke PDF.

GitHub Pages menyajikan halaman statis. Kode halaman memproses file pilihan di memori browser dan tidak mengirimkan rekaman, suara atau titik analisis ke layanan lain. Aplikasi tidak menyimpan riwayat sesi. Ekspor hasil sebelum menutup tab, memuat ulang atau mengganti video. Tinjau isi hasil ekspor sebelum membagikannya.

Font DM Sans beserta lisensi SIL Open Font License disertakan di dalam `index.html`.
