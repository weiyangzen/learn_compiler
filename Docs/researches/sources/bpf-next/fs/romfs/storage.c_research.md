# Research: sources/bpf-next/fs/romfs/storage.c

Source group: `group-003656-d8287806d88c`
Grouped report: `Docs/researches/groups/group-003656-d8287806d88c_research.md`

## `sources/bpf-next/fs/romfs/storage.c`
- Purpose: backend-neutral storage helpers for RomFS reads and string operations, with separate MTD and block-device implementations.
- Important symbols: MTD helpers `romfs_mtd_read/strnlen/strcmp`; block helpers `romfs_blk_read/strnlen/strcmp`; public dispatchers `romfs_dev_read()`, `romfs_dev_strnlen()`, and `romfs_dev_strcmp()` enforce filesystem bounds before choosing `s_mtd` or `s_bdev`.
- Dependencies/config: compile-time split across `CONFIG_ROMFS_ON_MTD` and `CONFIG_ROMFS_ON_BLOCK`; block path uses `sb_bread()`/`buffer_head`; MTD path uses `mtd_read()`. There is a hard `#error` if neither backing store is compiled.
- Integration role: low-level I/O shim used by higher-level RomFS parsing code (`super.o` not shown) to access image bytes safely and uniformly.
- Risks: pointer arithmetic on `void *buf` in `romfs_blk_read()` relies on kernel/GNU C behavior; string compare logic assumes trailing NUL semantics from on-disk format; short reads are converted to `-EIO`.
- Study notes: the public helpers are the main API surface. They centralize size-limit checks via `romfs_maxsize()` before dispatching to the backing-store-specific implementation.
