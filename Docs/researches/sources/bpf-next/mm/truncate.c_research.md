# Research: sources/bpf-next/mm/truncate.c

Source group: `group-004019-2a2c71fc8e36`
Grouped report: `Docs/researches/groups/group-004019-2a2c71fc8e36_research.md`

## `sources/bpf-next/mm/truncate.c`
- Purpose: provides the generic page-cache truncation and invalidation machinery used by filesystems when shrinking files, punching holes, evicting inodes, or invalidating cached data.
- Important symbols: `truncate_inode_pages_range()` is the main range truncation engine; `truncate_inode_partial_folio()` handles boundary folios and large-folio splitting; `invalidate_inode_pages2_range()` is the stronger invalidate path that can unmap and launder folios; `truncate_pagecache*()` and `truncate_setsize()` are the filesystem-facing wrappers.
- Exceptional/XArray handling: `clear_shadow_entries()` removes workingset shadow entries; `truncate_folio_batch_exceptionals()` strips non-folio entries and has special DAX/shmem behavior; many loops use `find_get_entries()` / `find_lock_entries()` and then post-filter exceptionals.
- Integration role: filesystem `a_ops` hooks (`invalidate_folio`, `launder_folio`, `free_folio`) are invoked here; rmap/unmap helpers ensure page tables stop referencing truncated data; `pagecache_isize_extended()` handles post-EOF cleanup after file growth.
- Large-folio behavior: partial truncation zeroes the affected range, invalidates private state, and then tries `try_folio_split_to_order()`; if split fails, it may unmap to force PTE refaults and can return `false` to avoid incorrectly dropping an unsplit folio.
- Risks/study notes: this code deliberately uses multi-pass scans because the page cache/XArray is observed locklessly; DAX exceptional handling differs from normal/shmem; the “double `unmap_mapping_range()`” in `truncate_pagecache()` is a correctness detail for COW races, not just an optimization.
