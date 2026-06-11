# Research: sources/bpf-next/fs/squashfs/Kconfig

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/Kconfig`
- Purpose: exposes SquashFS build-time policy for enabling the filesystem, decompression mode, compression codecs, xattrs, fragment cache sizing, and device-block-size/caching tradeoffs.
- Important config: `SQUASHFS` gates the whole subsystem; `SQUASHFS_FILE_CACHE` vs `SQUASHFS_FILE_DIRECT` chooses copy-through-buffer vs direct-to-page-cache reads; `SQUASHFS_DECOMP_*` and `SQUASHFS_CHOICE_DECOMP_BY_MOUNT` control decompressor parallelism; codec toggles select `ZLIB_INFLATE`, `LZ4_DECOMPRESS`, `LZO_DECOMPRESS`, `XZ_DEC`, `ZSTD_DECOMPRESS`.
- Integration role: the Makefile and many code paths are compiled conditionally from these symbols. `SQUASHFS_MOUNT_DECOMP_THREADS` enables the `threads=` mount option handled in `super.c`.
- Risks: some options materially change runtime semantics and memory use. `SQUASHFS_COMP_CACHE_FULL` increases page-cache retention for compressed blocks; `SQUASHFS_4K_DEVBLK_SIZE` changes I/O granularity; decompressor mode choices affect contention and allocation pressure.
- Study notes: the help text is unusually explicit about performance tradeoffs, and it matches implementation split points in `file_cache.c`, `file_direct.c`, and the `decompressor_*` files.
