# Research: sources/bpf-next/fs/fat/dir.c

Source group: `group-003583-a578be380ba5`
Grouped report: `Docs/researches/groups/group-003583-a578be380ba5_research.md`

## `sources/bpf-next/fs/fat/dir.c`
- Purpose: FAT/VFAT directory entry scanning, long-name parsing, readdir/ioctl enumeration, empty-directory checks, and insertion/removal/allocation of directory slots.
- Important symbols: `fat_get_entry()`/`fat__get_entry()` iterate directory entries through `fat_bmap()`; `fat_parse_long()` reconstructs VFAT LFN slot chains; `fat_parse_short()` decodes 8.3 names; `fat_search_long()` resolves a name to `fat_slot_info`; `fat_add_entries()` and `fat_remove_entries()` mutate directory contents; `fat_alloc_new_dir()` creates `.` and `..`.
- Dependencies: relies on `fat_bmap()`, inode lookup via `fat_iget()`, cluster allocation/freeing via `fat_alloc_clusters()`/`fat_free_clusters()`, chain growth via `fat_chain_add()`, timestamp conversion via `fat_time_unix2fat()`, and mount options/NLS tables from `msdos_sb_info`.
- Integration role: this is the shared directory engine used by both `namei_msdos.c` and `namei_vfat.c`. It bridges raw on-disk slots and higher-level inode construction (`fat_build_inode()`), as well as ioctl-based legacy VFAT directory reads.
- Risks: LFN parsing is stateful and tolerant of malformed chains by falling back to short names; directory modification is multi-stage and crash windows exist between shortname removal and longname cleanup or between cluster initialization and chain attachment; sync behavior depends on `IS_DIRSYNC`.
- Study notes: `fat_slot_info` is the key handoff structure for create/rename/unlink flows. `fat_make_i_pos()` creates stable on-disk identifiers used later for inode hashing and NFS handles.
