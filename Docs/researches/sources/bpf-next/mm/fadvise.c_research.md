# Research: sources/bpf-next/mm/fadvise.c

Source group: `group-003997-2aa900ba817b`
Grouped report: `Docs/researches/groups/group-003997-2aa900ba817b_research.md`

## `sources/bpf-next/mm/fadvise.c`
Purpose: implementation of `generic_fadvise()` / `vfs_fadvise()` and syscall frontends for POSIX file access pattern advice.

Important symbols/configuration:
- `generic_fadvise()` handles `POSIX_FADV_NORMAL`, `RANDOM`, `SEQUENTIAL`, `WILLNEED`, `NOREUSE`, `DONTNEED`.
- DAX and `noop_backing_dev_info` bypass most behavior and only validate advice values.
- Syscall layer: `ksys_fadvise64_64`, `SYSCALL_DEFINE4(fadvise64_64)`, plus compat / legacy variants under config guards.

Dependencies/integration:
- Adjusts per-file state (`file->f_ra.ra_pages`, `file->f_mode` bits `FMODE_RANDOM` / `FMODE_NOREUSE`).
- Invokes page-cache and writeback helpers: `force_page_cache_readahead`, `filemap_flush_range`, `mapping_try_invalidate`, `invalidate_mapping_pages`, LRU drains.
- Depends on inode sizing and backing-device readahead defaults.

Risks:
- Range math is careful because `len==0` means “to EOF” and overflow must not UB; this code uses unsigned arithmetic explicitly.
- `DONTNEED` intentionally preserves partial end pages in many cases; callers expecting exact discard granularity may be surprised.
- Behavior is advisory only; many modes just tweak heuristics rather than forcing immediate effects.

Study notes:
- Good file for understanding how VFS turns POSIX advice into readahead and page-cache invalidation behavior.
- `FMODE_NOREUSE` is set/cleared here but the actual consumption semantics live elsewhere.
