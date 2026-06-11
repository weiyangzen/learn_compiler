# Research: sources/bpf-next/fs/btrfs/free-space-tree.h

Source group: `group-003537-18c3c171bb6d`
Grouped report: `Docs/researches/groups/group-003537-18c3c171bb6d_research.md`

## `sources/bpf-next/fs/btrfs/free-space-tree.h`
- Purpose: interface for free-space tree operations and bitmap sizing constants.
- Important symbols/config: `BTRFS_FREE_SPACE_BITMAP_SIZE` and `BTRFS_FREE_SPACE_BITMAP_BITS`; exported APIs for tree create/delete/rebuild/load, block-group add/remove, per-range add/remove, orphan cleanup, and `btrfs_search_free_space_info` / `btrfs_free_space_root`. Test-only exports expose internal conversion and mutation helpers.
- Dependencies/integration: used by code that decides whether free space is tracked through the compat-ro tree instead of cache v1. The header is intentionally thin; most policy lives in `free-space-tree.c`.
- Risks/study notes: the constant comment matters: bitmap items are not assumed to always be the default size, so readers must honor per-item `key.offset`/computed bitmap length instead of assuming 256 bytes.
