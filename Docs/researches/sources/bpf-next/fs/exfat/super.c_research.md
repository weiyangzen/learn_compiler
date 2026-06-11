# Research: sources/bpf-next/fs/exfat/super.c

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/exfat/super.c`
- Mount/lifecycle core for exFAT: parses `fs_context` parameters, validates boot/boot-checksum regions, initializes `super_block`, root inode, bitmap/upcase tables, and registers/unregisters the filesystem type.
- Important symbols: `exfat_sops`, `exfat_context_ops`, `exfat_parameters`, `exfat_fill_super()`, `__exfat_fill_super()`, `exfat_read_boot_sector()`, `exfat_verify_boot_region()`, `exfat_reconfigure()`, `exfat_force_shutdown()`. Mount options include `uid/gid`, masks, `iocharset`, `errors`, `discard`, `sys_tz`, `time_offset`, `zero_size_dir`.
- Dependencies/integration: heavy VFS integration (`get_tree_bdev`, `super_operations`, `fs_context` API, NLS loading) plus exFAT-private helpers from `exfat_raw.h`/`exfat_fs.h` for bitmap, upcase, root-dir parsing, dirty-volume handling, inode ops, and hashing.
- Risks/study notes: ownership of `iocharset` is manual (`exfat_free_iocharset`/`param->string = NULL`); remount rejects options already cached in dentries/inodes; dirty flag is cleared during unmount/remount paths under `s_lock`; boot-sector/blocksize recalibration is failure-prone and worth tracing end-to-end from `exfat_init_fs_context()` to `d_make_root()`.
