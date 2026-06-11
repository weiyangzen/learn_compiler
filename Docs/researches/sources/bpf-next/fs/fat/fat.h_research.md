# Research: sources/bpf-next/fs/fat/fat.h

Source group: `group-003583-a578be380ba5`
Grouped report: `Docs/researches/groups/group-003583-a578be380ba5_research.md`

## `sources/bpf-next/fs/fat/fat.h`
- Purpose: core FAT internal header defining mount options, in-memory superblock/inode state, helper inlines, and cross-file function contracts.
- Important symbols: `struct fat_mount_options`, `struct msdos_sb_info`, `struct msdos_inode_info`, and `struct fat_slot_info` define most shared state; helpers like `MSDOS_SB()`, `MSDOS_I()`, `is_fat12/16/32()`, `fat_make_mode()`, `fat_make_attrs()`, `fat_checksum()`, `fat_clus_to_blknr()`, `fat_get_start()`/`fat_set_start()` encode critical on-disk rules.
- Dependencies: pulls in Linux buffer, NLS, ratelimit, MSDOS on-disk format, and fs_context parsing headers. Function prototypes connect all FAT submodules: cache, dir, FAT entry access, file ops, inode handling, misc/time logic, and NFS export support.
- Integration role: establishes the ABI-like internal contract of the FAT subsystem. Many concurrency and lifetime assumptions are visible here, including cache lock fields, hash tables, `truncate_lock`, and metadata buffer tracking.
- Risks: several invariants are implicit in fields rather than type-safe APIs, especially `mmu_private`, `i_start`/`i_logstart`, `cache_valid_id`, and `i_pos`; misuse across files can corrupt chain traversal or inode identity.
- Study notes: this file is the best map of subsystem structure. Trace call graphs from the extern groups at the bottom to understand layering: `fatent` for FAT table access, `cache` for mapping acceleration, `dir` for slot manipulation, `inode` for VFS integration, `misc` for error/time/update helpers.
