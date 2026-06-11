# Research: sources/bpf-next/fs/hpfs/super.c

Source group: `group-003594-6e330562260b`
Grouped report: `Docs/researches/groups/group-003594-6e330562260b_research.md`

## `sources/bpf-next/fs/hpfs/super.c`
- Purpose: HPFS superblock lifecycle, mount/remount option parsing, filesystem dirty/clean bookkeeping, `statfs`, and HPFS-specific `ioctl` handling.
- Important symbols: `mark_dirty` / `unmark_dirty` toggle the spare block flags on sector 17; `hpfs_error` centralizes corruption policy (`continue`, `remount-ro`, `panic`); `hpfs_stop_cycles` is a corruption guard for cyclic on-disk structures; `hpfs_fill_super` validates boot/super/spare blocks, initializes `hpfs_sb_info`, and builds the root inode/dentry; `hpfs_reconfigure` applies remount settings but rejects `timeshift` changes.
- Configuration: `hpfs_param_spec` defines mount options such as `uid`, `gid`, `umask`, `case`, `check`, `errors`, `eas`, `chkdsk`, `timeshift`. `hpfs_init_fs_context` seeds defaults and copies current settings for remount.
- Dependencies: relies heavily on helpers from `hpfs_fn.h` (`hpfs_map_sector`, `hpfs_load_bitmap_directory`, `hpfs_load_code_page`, `hpfs_read_inode`, `hpfs_trim_fs`, etc.), VFS `fs_context` parsing, buffer-head I/O, and RCU teardown for `hpfs_sb_info`.
- Integration role: installs `hpfs_sops`, registers `file_system_type hpfs_fs_type`, and exposes `FITRIM` through `hpfs_ioctl`; it is the entry point from generic mount code into HPFS-specific metadata validation.
- Risks: error handling mutates `s->s_flags |= SB_RDONLY` directly after runtime corruption; several failure paths collapse to `-EINVAL`, losing cause detail; dirty-bit policy depends on successful writes to fixed sector 17; root inode post-processing assumes `map_dirent` can find `"."` metadata.
- Study notes: track the mount path through `hpfs_get_tree -> get_tree_bdev -> hpfs_fill_super`; compare `sb_err`/`sb_chkdsk` behavior against `hpfs_error`; the free-space cache (`sb_n_free`, `sb_n_free_dnodes`) is lazy and bitmap-backed.
