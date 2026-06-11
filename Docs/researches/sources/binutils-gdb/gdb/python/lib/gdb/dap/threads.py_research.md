# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/threads.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/threads.py`
- Purpose: implements DAP `threads`.
- Important symbols/config: `_thread_name` prefers `thr.name`, then `thr.details`, then `Thread #<num>` fallback; `threads()` enumerates `gdb.selected_inferior().threads()` and uses `global_num` as DAP IDs.
- Dependencies/integration/risks: depends only on `gdb` and `request`; thread listing is inferior-local, so multi-inferior semantics are intentionally not expanded here.
