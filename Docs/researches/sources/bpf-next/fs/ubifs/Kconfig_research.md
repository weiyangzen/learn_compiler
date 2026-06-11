# Research: sources/bpf-next/fs/ubifs/Kconfig

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/ubifs/Kconfig`
- Purpose: Kconfig surface for UBIFS and its optional features.
- Important symbols/configuration: `UBIFS_FS` depends on `MTD_UBI`; optional compression toggles `UBIFS_FS_LZO/ZLIB/ZSTD`; `UBIFS_ATIME_SUPPORT`; `UBIFS_FS_XATTR`; `UBIFS_FS_SECURITY`; `UBIFS_FS_AUTHENTICATION` with `KEYS`, `CRYPTO_HMAC`, `SYSTEM_DATA_VERIFICATION`.
- Dependencies: crypto selections and fs encryption selections are conditionally pulled in.
- Integration role: defines which UBIFS source files/features are built and what on-flash features users may read.
- Risks: disabling compressors can make existing filesystems unreadable; help text says so explicitly.
- Study notes: authentication is independent of encryption and requires separately chosen hash algorithms.
