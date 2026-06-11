# Research: sources/binutils-gdb/gdb/python/lib/gdb/frames.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/frames.py`
- Purpose: internal frame-filter execution pipeline used by both ordinary backtrace printing and DAP frame enumeration.
- Important symbols/config: `return_list` resolves filter registries for `all/global/progspace/objfile`; `_sort_list` merges, sorts by `priority`, and filters by `enabled`; `_frame_iterator` wraps raw frames in `FrameDecorator` or `DAPFrameDecorator`, applies registered filters, and slices forward or backward.
- Dependencies/integration/risks: depends on `gdb.FrameDecorator` and `gdb.FrameIterator`; badly implemented filters are tolerated via defaulted `priority`/`enabled`, but filter chaining still trusts each filter’s `filter()` behavior and elided-frame semantics are chosen here (“after” the eliding frame).
