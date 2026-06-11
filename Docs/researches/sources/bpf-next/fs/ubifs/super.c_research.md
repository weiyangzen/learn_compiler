# Research: sources/bpf-next/fs/ubifs/super.c

Source group: `group-003678-3fa425341aa4`
Grouped report: `Docs/researches/groups/group-003678-3fa425341aa4_research.md`

## `sources/bpf-next/fs/ubifs/super.c`
- Purpose: main UBIFS/VFS integration layer: module init/exit, mount/remount/unmount flow, inode instantiation/validation/writeback, mount option parsing, and early/late constant initialization.
- Key symbols/config: module param `ubifs_default_version`; mount pipeline `mount_ubifs()`; remount helpers `ubifs_remount_rw()`/`ubifs_remount_ro()`; inode paths `ubifs_iget()`, `validate_inode()`, `ubifs_write_inode()`, `ubifs_evict_inode()`; fs-context hooks `ubifs_parse_param()`, `ubifs_get_tree()`, `ubifs_fill_super()`.
- Dependencies/integration: ties together UBI volume opening, superblock/master/LPT/journal/orphan/recovery/auth/sysfs/debug subsystems, background commit thread creation, shrinker registration, compressor init, and VFS `super_operations`.
- Risks: mount error paths are large and order-sensitive; RW mount/remount requires careful sequencing of recovery, dirty-master updates, GC reservation, and buffer/thread allocation; source parsing in `open_ubi()` accepts multiple legacy syntaxes and invalid inputs return `invalf()`.
- Study notes: `init_constants_early()` seeds node-size/range tables before the superblock is read, while `init_constants_sb()` and `init_constants_master()` finish geometry after superblock/master parsing; `mount_ubifs()` is the best map of subsystem bring-up order.
