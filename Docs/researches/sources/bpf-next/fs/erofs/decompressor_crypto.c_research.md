# Research: sources/bpf-next/fs/erofs/decompressor_crypto.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/decompressor_crypto.c`
- Purpose: optional hardware-accelerated decompression path using the kernel crypto acomp API.
- Important symbols: `z_erofs_crypto_decompress()`, `z_erofs_crypto_enable_engine()`, `z_erofs_crypto_disable_all_engines()`, engine table `z_erofs_crypto[]`, and helper `__z_erofs_crypto_decompress()`.
- Dependencies/integration: used by other backends such as DEFLATE when `CONFIG_EROFS_FS_ZIP_ACCEL` is enabled. Converts page arrays into scatterlists and submits `crypto_acomp_decompress()`.
- Risks: only engines listed in `z_erofs_crypto[]` can be enabled; many slots are empty. Error handling normalizes crypto failures to `-EIO`, so detailed device-specific errors are lost.
- Study notes: engine enabling is name-based and global under `z_erofs_crypto_rwsem`; the backend is optional and callers must handle `-EOPNOTSUPP`.
