# Research: sources/bpf-next/io_uring/rw.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/rw.h`
- Purpose: declarations and async state structure for read/write requests.
- Important symbols: `struct io_async_rw`, `struct io_meta_state`, exported prep/issue functions, cleanup hooks, `io_rw_cache_free()`.
- Dependencies/integration: shared between request prep/issue code and alloc-cache management.
- Risks/study notes: `struct io_async_rw` overlays buffered-IO waitqueue state with metadata state in a union, so callers must keep those modes mutually exclusive.
