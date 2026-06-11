# Research: sources/bpf-next/fs/fat/cache.c

Source group: `group-003583-a578be380ba5`
Grouped report: `Docs/researches/groups/group-003583-a578be380ba5_research.md`

## `sources/bpf-next/fs/fat/cache.c`
- Purpose: per-inode FAT cluster-chain cache and block mapping helpers. It accelerates repeated file-cluster to disk-cluster walks and backs `fat_bmap()`/read-write path mapping.
- Important symbols: `FAT_MAX_CACHE` caps entries at 8; `struct fat_cache` stores a file-cluster start, disk-cluster start, and contiguous run length; `fat_cache_lookup()`, `fat_cache_add()`, `fat_cache_inval_inode()` implement LRU-like lookup/invalidate; `fat_get_cluster()` is the main chain walker; `fat_bmap()` handles root-dir special cases and EOF checks.
- Dependencies: uses `MSDOS_I(inode)` cache state from `fat.h`, FAT entry I/O via `fat_ent_read()`/`fatent_*`, cluster validation via `fat_valid_entry()`, and error reporting via `fat_fs_error*()`.
- Integration role: sits on the hot path for `inode.c` block mapping, directory reads in `dir.c`, truncation/free in `file.c`, and cluster extension logic elsewhere. `fat_get_mapped_cluster()` converts cluster results into physical sector runs.
- Risks: cache allocation races are handled with recheck-after-alloc, but correctness depends on `cache_valid_id` invalidation discipline; loop detection is bounded by `s_maxbytes >> cluster_bits`; EOF vs invalid-free entries are distinguished and can produce different caller behavior.
- Study notes: pay attention to the two coordinate systems: `fclus` is cluster index within file, `dclus` is FAT cluster number on disk. `fat_get_cluster()` may return `FAT_ENT_EOF` rather than hard error when traversal ends before the requested logical cluster.
