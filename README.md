# proyek-machine-learning-pemula
Proyek akhir Dicoding Belajar Machine Learning untuk Pemula: clustering dan klasifikasi dengan Python

# Proyek Machine Learning untuk Pemula

Proyek akhir saya di kelas Belajar Machine Learning untuk Pemula dari Dicoding. Di proyek ini saya mengolah data transaksi pelanggan, mengelompokkan pelanggan menjadi 2 kelompok, lalu melatih model untuk menebak pelanggan baru masuk kelompok yang mana.

## Data

Dataset berisi 2.537 baris dan 16 kolom. Kolom yang dipakai antara lain umur pelanggan (CustomerAge), jumlah transaksi (TransactionAmount), saldo akun (AccountBalance), durasi transaksi (TransactionDuration), percobaan login (LoginAttempts), jenis transaksi, jalur transaksi, lokasi, dan pekerjaan pelanggan.

## Yang dikerjakan

1. Clustering
   Data dibersihkan dari nilai kosong dan duplikat, outlier ditangani, kategori diubah menjadi angka, dan skala angka disamakan dengan StandardScaler. Umur juga dikelompokkan menjadi Muda, Paruhbaya, dan Tua. Setelah itu model K-Means membagi pelanggan menjadi 2 cluster, dan hasilnya divisualkan dengan PCA.

2. Klasifikasi
   Hasil cluster dijadikan label Target. Model Decision Tree dan Random Forest dilatih untuk menebak label tersebut, lalu dinilai dengan accuracy, precision, recall, dan F1-score. Random Forest juga di-tuning dengan GridSearchCV.

## Hasil

- Cluster 0: rata-rata umur 45,06 tahun, saldo 5.142, jumlah transaksi 255,55
- Cluster 1: rata-rata umur 44,33 tahun, saldo 5.059, jumlah transaksi 258,15

Cluster 0 sedikit lebih tua dan saldonya sedikit lebih tinggi. Cluster 1 sedikit lebih muda dan saldonya sedikit lebih rendah. Perbedaan kedua kelompok sebenarnya tipis, jadi hasil ini lebih cocok dibaca sebagai latihan memahami alur machine learning dari awal sampai akhir.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, dan Google Colab.
