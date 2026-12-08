# DevProfile — Praktik Git & GitHub

Repository ini berisi hasil praktik pembelajaran **Version Control**, **Git**, **GitHub**, dan **Conventional Commits** dalam pengembangan aplikasi frontend.

## 1. Fungsi Version Control & Git
- **Version Control** mencatat setiap perubahan kode dari waktu ke waktu sehingga pengembang bisa menelusuri riwayat perubahan dan kembali ke versi aman jika terjadi kesalahan.
- **Git** menyimpan riwayat perubahan secara lokal di perangkat pengembang, memudahkan eksperimen fitur baru lewat *branch*, dan mendukung kerja sama tim.

## 2. Alur Kerja & Perintah Dasar Git
- **Working Directory**: Tempat file proyek diedit langsung.
- **Staging Area**: Tempat memilih perubahan yang siap di-commit (`git add`).
- **Repository**: Penyimpanan riwayat versi permanen (`git commit`).

Perintah utama yang dipraktikkan:
- `git init`: Menginisialisasi repository Git lokal.
- `git status`: Memeriksa status perubahan file.
- `git add <file>` / `git add .`: Memasukkan perubahan ke staging area.
- `git commit -m "..."`: Menyimpan snapshot perubahan ke riwayat repository.
- `git log --oneline`: Melihat daftar riwayat commit secara ringkas.

## 3. Branching, Merging, & Remote Repository
- `git switch -c <nama-branch>`: Membuat dan berpindah ke branch fitur.
- `git switch main` & `git merge <nama-branch>`: Menggabungkan perubahan fitur ke branch utama `main`.
- `git remote add origin <url>`: Menghubungkan folder lokal ke repository GitHub.
- `git push` & `git pull`: Mengirim perubahan ke GitHub dan mengambil pembaruan dari GitHub.
- `git clone <url>`: Menyalin repository dari GitHub ke direktori lokal.

## 4. Conventional Commits
Format: `tipe(scope): deskripsi singkat`
- `feat`: Menambah fitur baru (contoh: `feat: inisialisasi struktur dasar halaman profil`).
- `style`: Mengubah tampilan/gaya tanpa mengubah logika (contoh: `style: tambah styling tema gelap dan tata letak kartu`).
- `docs`: Menambah atau memperbarui dokumentasi (contoh: `docs: tambah dokumentasi lengkap pembelajaran git dan github`).