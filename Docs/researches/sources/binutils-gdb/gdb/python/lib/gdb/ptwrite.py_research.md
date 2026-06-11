# Research: sources/binutils-gdb/gdb/python/lib/gdb/ptwrite.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/ptwrite.py`
- Purpose: manages per-thread Intel PTWRITE filter objects and trace invalidation when filter policy changes.
- Important symbols/config: `_ptwrite_filter` caches filters by `thread.ptid`; `register_filter_factory` validates a callable-or-None factory, clears all existing traces, resets cache, and stores the factory; `get_filter` lazily instantiates a filter for the current thread.
- Dependencies/integration/risks: depends on `gdb.current_recording`, inferior/thread iteration, and `thread_exited` events; changing the factory is globally disruptive because it clears traces for all threads/all inferiors to force re-decoding.
