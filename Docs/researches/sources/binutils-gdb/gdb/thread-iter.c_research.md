# Research: sources/binutils-gdb/gdb/thread-iter.c

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/thread-iter.c`
Purpose: implementation of iterator advancement/filtering over GDB’s inferior/thread intrusive lists. Important symbols: `all_threads_iterator::all_threads_iterator(begin_t)`, `all_threads_iterator::advance`, `all_matching_threads_iterator` constructor, `m_inf_matches`, and mode-specific `advance()`. Dependencies: globals/types from `gdbthread.h` and `inferior.h`, especially `inferior_list`, `thread_list`, `process_stratum_target`, and `ptid_t`. Integration: underpins thread scans used elsewhere without exposing raw list-walking boilerplate. Risks/study notes: the constructor path for `ALL_THREADS_OF_INFERIOR` assumes `find_inferior_pid` returning a non-null inferior implies `thread_list.front()` is valid; the code also relies on pointer-backed intrusive iterators remaining valid under the expected mutation patterns.
