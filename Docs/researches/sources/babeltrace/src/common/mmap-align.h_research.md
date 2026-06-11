# Research: sources/babeltrace/src/common/mmap-align.h

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/common/mmap-align.h`
- Purpose: wraps `bt_mmap()`/`bt_munmap()` to support mappings whose file offsets are not page-size aligned.
- Important symbols/configuration: `struct mmap_align_data` stores both the real page-aligned mapping and the caller-facing adjusted pointer; `mmap_align()` aligns the offset down and extends the mapping length with `BT_ALIGN`; `munmap_align()` unmaps the real range.
- Dependencies/integration: depends on `common/align.h`, `compat/mman.h`, and `bt_common_get_page_size()`/`bt_mmap_get_offset_align_size()`.
- Risks: returned value is `MAP_FAILED` cast to `struct mmap_align_data *`; callers must unmap with `munmap_align()`, not `bt_munmap()` directly; overflow around `length + offset - page_aligned_offset` is not explicitly guarded here.
- Study notes: on Windows, offset alignment follows allocation granularity instead of page size through `bt_mmap_get_offset_align_size()`.
