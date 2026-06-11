# Research: sources/binutils-gdb/gdb/thread-iter.h

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/thread-iter.h`
Purpose: public iterator/range layer for traversing threads, filtered threads, and safe deletion-aware thread scans. Important symbols: `inf_threads_iterator`, `all_threads_iterator`, `all_matching_threads_iterator`, `non_exited_thread_filter`, safe iterator aliases, and range adapters such as `all_matching_threads_range` and `all_non_exited_threads_range`. Dependencies: `filtered-iterator`, `iterator-range`, `safe-iterator`, intrusive lists, `thread_info`, `inferior`, `process_stratum_target`, `ptid_t`. Integration: this is the type-level API consumed by thread-management code and range-for loops throughout GDB. Risks/study notes: equality is pointer-based (`m_thr` only), so end semantics are simple but assume unique live node addresses; the filtered/safe aliases are central to avoiding use-after-delete during thread pruning.
