# Research: sources/bpf-next/fs/exfat/fatent.c

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exfat/fatent.c`
- Purpose: FAT entry I/O, FAT mirroring, cluster-chain allocation/freeing, contiguous-chain materialization, and block readahead helpers.
- Important symbols: `exfat_ent_get()`/`exfat_ent_set()` are the fundamental FAT read/write operations with validation; `exfat_chain_cont_cluster()` converts a no-FAT-chain run into explicit FAT links; `exfat_alloc_cluster()` allocates clusters using the bitmap and optionally writes FAT links; `exfat_free_cluster()` clears bitmap bits and issues discard; `exfat_find_last_cluster()` and `exfat_count_num_clusters()` traverse chains.
- Dependencies: buffer-head/block APIs, bitmap operations from `balloc.c`, and layout helpers from headers.
- Integration role: allocator/traversal backend for file growth, directory expansion, truncation, and cluster mapping.
- Risks/study notes: `ALLOC_NO_FAT_CHAIN` is an optimization for contiguous extents, but allocation may flip a file to `ALLOC_FAT_CHAIN` when continuity breaks or allocation wraps. Freeing detects chain loops heuristically and falls back to recomputing `used_clusters` from the bitmap.
