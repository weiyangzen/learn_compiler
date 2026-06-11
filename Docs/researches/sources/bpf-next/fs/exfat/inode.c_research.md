# Research: sources/bpf-next/fs/exfat/inode.c

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exfat/inode.c`
- Purpose: inode writeback, block mapping, address-space ops, inode hash table, inode construction, and eviction.
- Important symbols: `__exfat_write_inode()` writes FILE+STREAM dentries from in-memory inode state; `exfat_map_cluster()` translates or allocates cluster offsets; `exfat_get_block()` is the central block mapper for buffered/direct I/O and mmap; `exfat_aops` wires in read/write/readahead/direct-IO/bmap; `exfat_build_inode()` and `exfat_fill_inode()` create VFS inodes from on-disk directory info.
- Dependencies: cluster cache (`cache.c`), FAT/bitmap allocators (`fatent.c`), directory-entry I/O (`dir.c`), and time/attr helpers (`misc.c`, `exfat_fs.h`).
- Integration role: bridges VFS page-cache/block I/O with exFAT cluster chains and directory records.
- Risks/study notes: `valid_size` vs `i_size` handling is central here too, especially in `exfat_get_block()` for partially written tail blocks. Allocation can mutate an inode from no-FAT-chain to FAT-chain. The inode hash is keyed by on-disk directory position `i_pos`, not by start cluster.
