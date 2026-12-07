# Analisis-data-statistika_RB_3_2026
# Pengaruh Pendapatan Orang Tua terhadap Uang Saku Mahasiswa ITERA

Proyek tugas besar yang menganalisis hubungan dan pengaruh pendapatan orang tua
terhadap uang saku bulanan mahasiswa Institut Teknologi Sumatera (ITERA).

## Latar Belakang
Uang saku menjadi penopang utama kebutuhan bulanan mahasiswa dan kerap dikaitkan
dengan kondisi ekonomi keluarga. Namun, pendapatan orang tua tidak selalu sejalan
dengan uang saku yang diterima karena perbedaan pengelolaan anggaran dan kebutuhan
tiap mahasiswa.

## Data
Data sekunder hasil kuesioner mahasiswa yang diberikan oleh dosen pengampu.
Variabel yang digunakan:
- **X:** pendapatan orang tua per bulan (juta rupiah)
- **Y:** uang saku per bulan (juta rupiah)

## Metode
1. Eksplorasi data (boxplot dan diagram pencar)
2. Regresi linier sederhana dengan *Ordinary Least Squares* (OLS)
3. Uji asumsi: plot residual, Shapiro-Wilk, Breusch-Pagan
4. Evaluasi: uji t dengan galat baku *robust*, interval kepercayaan 95%, dan R²

## Hasil Utama
- Pendapatan orang tua berhubungan positif dan signifikan dengan uang saku
  (r = 0,431; p < 0,001).
- Setiap kenaikan pendapatan orang tua Rp1 juta per bulan berkaitan dengan
  kenaikan rata-rata uang saku sekitar Rp67.700 per bulan.
- Pendapatan orang tua menjelaskan 18,6% variasi uang saku; 81,4% sisanya
  dipengaruhi faktor lain di luar model.

## Alat
R (`ggplot2`, `lmtest`, `sandwich`)
