# Research: sources/bpf-next/fs/nilfs2/alloc.c

Source group: `group-003622-50e999d86499`
Grouped report: `Docs/researches/groups/group-003622-50e999d86499_research.md`

## `sources/bpf-next/fs/nilfs2/alloc.c`
Purpose: persistent object allocator for NILFS2 metadata objects such as DAT entries and disk inodes. It manages grouped bitmap/descriptor structures stored in metadata files and provides prepare/commit/abort flows for allocation and freeing.

Important symbols/configuration: geometry helpers (`nilfs_palloc_groups_per_desc_block`, `nilfs_palloc_groups_count`, `nilfs_palloc_desc_blkoff`, `nilfs_palloc_bitmap_blkoff`, `nilfs_palloc_entry_blkoff`), cache-aware block fetchers (`nilfs_palloc_get_block`, `*_get_desc/bitmap/entry_block`), and the transactional allocator API (`nilfs_palloc_prepare_alloc_entry`, `commit_alloc_entry`, `abort_alloc_entry`, `prepare_free_entry`, `commit_free_entry`, `freev`). `nilfs_palloc_cache` integration avoids repeated metadata lookups through `prev_desc/prev_bitmap/prev_entry`.

Dependencies/integration: depends on NILFS metadata infrastructure (`mdt.h`, buffer-head based block access, `nilfs_mdt_*` helpers) and uses per-group spinlocks from the metadata blockgroup lock layer. The allocator is reused by bmap/DAT/inode-management code; `bmap.h` exposes it through `union nilfs_bmap_ptr_req`.

Risks: this code is highly concurrency- and corruption-sensitive. Correctness depends on paired prepare/commit/abort use, atomic little-endian bitmap operations, and exact mapping between entry numbers and descriptor/bitmap/entry blocks. Deletion/freev paths can prune empty entry or bitmap blocks; failures are often downgraded to warnings, so cleanup may become partial under I/O errors. There is also an explicit limitation in `nilfs_palloc_desc_block_init` for block sizes larger than `PAGE_SIZE`.

Study notes: first understand the on-disk geometry: descriptor block -> bitmap block -> entry blocks, grouped by `entries_per_group`. Then follow the allocation transaction flow, especially how a bit is tentatively set during prepare and later committed or rolled back.
