# Aturan Branch dan Perlindungan `main`

Dokumen ini dibuat pada Work Order 0.1. Perubahan aturan memerlukan persetujuan pemilik proyek.

## Branch

| Branch | Fungsi |
|---|---|
| `main` | Hanya berisi perubahan yang sudah di-review dan disetujui pemilik. |
| `segment-X.Y-nama-singkat` | Branch kerja satu subsegmen. Contoh: `segment-0.1-repo-governance`. |

Satu subsegmen = satu branch. Jangan menggabungkan beberapa subsegmen dalam satu branch.

## Alur kerja

1. Buat branch dari `main` terbaru.
2. Kerjakan hanya scope Work Order yang disetujui.
3. Sebelum commit, jalankan dan tinjau:
   - `git status`
   - `git diff --check`
   - `git diff` (tinjau seluruh perubahan)
   - pemeriksaan secret (manual hingga Segment 0.4 menyediakan alat)
4. Commit hanya setelah pemilik menyetujui. Pesan commit spesifik dan menyertakan ID Work Order, contoh: `chore(repo): initialize repository governance baseline [WO-0.1]`.
5. Buka Pull Request memakai template di `.github/pull_request_template.md`.
6. Merge ke `main` hanya setelah persetujuan eksplisit pemilik.

## Larangan tanpa persetujuan eksplisit pemilik

- Commit, push, dan merge.
- Force push (`--force`, `--force-with-lease`).
- Menghapus branch.
- Mengubah visibility repository.
- Mengubah remote atau menginisialisasi ulang / menghapus `.git`.

## Perlindungan `main`

Branch protection di GitHub untuk repo privat bergantung pada paket akun (Pro/Team/Enterprise).
Pemilik memeriksa ketersediaannya di Settings → Branches.

**Jika tersedia** (diaktifkan sendiri oleh pemilik, setelah persetujuan):
- Wajib Pull Request sebelum merge.
- Force push dan penghapusan `main` diblokir.
- Status check CI diwajibkan setelah Segment 0.3 selesai.

**Jika tidak tersedia**, aturan di bawah dijalankan secara manual:
- Tidak ada push langsung ke `main`; perubahan masuk lewat branch segmen.
- Sebelum merge: `git status` bersih, `git diff --check` lulus, diff ditinjau, tidak ada secret.
- Pemilik menyetujui merge secara eksplisit.

## Catatan

- Remote memakai SSH, bukan HTTPS.
- Aturan ini diperbarui bila paket GitHub berubah atau CI sudah aktif.
