# Research: sources/bpf-next/fs/hpfs/map.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/map.c`
- Purpose: map on-disk HPFS metadata structures into memory with sanity checks.
- Important symbols: `hpfs_map_dnode_bitmap()`, `hpfs_map_bitmap()`, `hpfs_prefetch_bitmap()`, `hpfs_load_code_page()`, `hpfs_load_bitmap_directory()`, `hpfs_load_hotfix_map()`, `hpfs_map_fnode()`, `hpfs_map_anode()`, `hpfs_map_dnode()`, `hpfs_fnode_dno()`.
- Dependencies: low-level buffer helpers from `buffer.c`, on-disk structure definitions from `hpfs.h`, and mount state in `hpfs_sb_info`.
- Integration role: validation boundary between raw sectors and higher-level alloc/file/dir code.
- Risks/study notes: mapping helpers aggressively reject malformed magic values, node counts, offsets, and dirent packing. Because many callers treat `NULL` as hard corruption, these checks directly shape filesystem error behavior.
