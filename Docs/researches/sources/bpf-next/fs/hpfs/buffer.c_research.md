# Research: sources/bpf-next/fs/hpfs/buffer.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/buffer.c`
- Purpose: low-level sector and 4-sector mapping helpers, including hotfix remapping and readahead.
- Important symbols: `hpfs_search_hotfix_map*()`, `hpfs_prefetch_sectors()`, `hpfs_map_sector()`, `hpfs_get_sector()`, `hpfs_map_4sectors()`, `hpfs_get_4sectors()`, `hpfs_brelse4()`, `hpfs_mark_4buffers_dirty()`.
- Dependencies: buffer-head/block APIs (`sb_bread`, `sb_getblk`, `sb_breadahead`), allocation for bounce 2 KiB buffers when sectors are not contiguous in memory.
- Integration role: foundational I/O primitive for nearly all higher-level HPFS code; also hides bad-sector hotfix translations from callers.
- Risks/study notes: callers must hold the global HPFS lock. Four-sector helpers may return copied buffers rather than direct buffer-head memory; writers must call `hpfs_mark_4buffers_dirty()` before release or edits are lost.
