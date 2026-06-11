# Research: sources/bpf-next/fs/nilfs2/sufile.c

Source group: `group-003624-7d8232d13751`
Grouped report: `Docs/researches/groups/group-003624-7d8232d13751_research.md`

## `sources/bpf-next/fs/nilfs2/sufile.c`
- Purpose: implements the segment-usage metadata file, which tracks clean/dirty/error state, live-block counts, allocation range, trimming, and resize of segments.
- Important symbols: `struct nilfs_sufile_info` extends `nilfs_mdt_info` with `ncleansegs` and allocation bounds; main APIs are `nilfs_sufile_alloc`, `nilfs_sufile_mark_dirty`, `nilfs_sufile_set_segment_usage`, `nilfs_sufile_resize`, `nilfs_sufile_trim_fs`, `nilfs_sufile_read`.
- Update model: single and vectorized updates go through `nilfs_sufile_update()` / `updatev()`, which lock `mi_sem`, fetch header and per-segment-usage blocks, and apply caller-supplied mutators like `nilfs_sufile_do_free`, `do_scrap`, `do_cancel_free`, `do_set_error`.
- Dependencies: metadata-file block access from `mdt.h`, on-disk segment usage layout from `sufile.h`/NILFS headers, tracepoints, and discard support in the block layer.
- Integration role: segment allocation/freeing, GC, resize, recovery, and checkpoint writeback all depend on sufile state being authoritative.
- Risks: hole blocks (`-ENOENT`) are treated differently depending on call site; counter maintenance between header fields and in-memory `ncleansegs` must stay synchronized; resize/truncate refuses ranges containing dirty or active segments.
- Study notes: allocation scans from `sh_last_alloc` within a configurable `[allocmin, allocmax]` range, then wraps outside it if needed; trim walks only clean segments and coalesces contiguous discard extents.
