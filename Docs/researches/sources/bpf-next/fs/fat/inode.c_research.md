# Research: sources/bpf-next/fs/fat/inode.c

Source group: `group-003583-a578be380ba5`
Grouped report: `Docs/researches/groups/group-003583-a578be380ba5_research.md`

## `sources/bpf-next/fs/fat/inode.c`
- Purpose: FAT superblock mount path, inode allocation/fill/writeback/eviction, block mapping for page cache and DIO, mount-option parsing, and filesystem registration lifecycle.
- Important symbols: `fat_fill_super()` is the main mount constructor; `fat_fill_inode()` populates VFS inodes from raw directory entries; `fat_get_block()`/`__fat_get_block()` implement block mapping plus cluster growth; `fat_aops` wires read/write/readahead/direct-IO; `fat_attach()`/`fat_detach()`/`fat_iget()` manage inode and directory hash tables; `fat_parse_param()`/`fat_init_fs_context()` build mount configuration.
- Dependencies: depends heavily on every other FAT module: mapping via `fat_bmap()`, directory sizing via `fat_get_cluster()` and `fat_subdirs()`, FAT entry access via `fat_ent_access_init()`, time conversion via `fat_time_*`, NLS loading, and export ops from `nfs.c`.
- Integration role: this is the subsystem hub. It binds on-disk FAT geometry to VFS superblock/inode operations, exposes address-space operations for regular files, and owns mount/remount/unmount behavior.
- Risks: mount-time BPB parsing has many geometry assumptions; root directory handling differs between FAT12/16 and FAT32; inode writeback retries on moving `i_pos`, but stale or unhashed entries are intentionally silently skipped; fallocate cleanup on eviction can still warn about corruption if final writeback fails.
- Study notes: separate the file into four concerns when reading: block I/O mapping, inode identity/hash management, mount/BPB parsing, and option parsing. The `fat_bios_param_block` is a normalized copy of the on-disk boot sector, not the boot sector itself.
