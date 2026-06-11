# Research: sources/binutils-gdb/gprofng/examples/mxv-pthreads/src/workload.c

Source group: `group-000458-969f23c9a025`
Grouped report: `Docs/researches/groups/group-000458-969f23c9a025_research.md`

## `sources/binutils-gdb/gprofng/examples/mxv-pthreads/src/workload.c`
Purpose: compute how rows are divided among threads and derive per-thread row index ranges.

Important symbols/configuration:
- `get_workload_stats` computes `rows_per_thread`, `remainder_rows`, and `active_threads`.
- If threads exceed rows, it caps useful work to one row per active thread and sets `active_threads = number_of_rows`.
- `determine_work_per_thread` distributes extra rows to the first `remainder_rows` threads.

Dependencies:
- Global `verbose`.
- Consumed by `main.c` before thread creation.

Integration role:
- Provides the non-overlap guarantee that makes the kernel race-free without locks.
- Shapes performance characteristics by choosing static contiguous row blocks.

Risks:
- `number_of_columns` parameter to `get_workload_stats` is unused.
- Load balancing is purely row-count based; it assumes each row costs roughly the same.
- No protection here against zero/negative inputs; safety depends on earlier CLI validation.

Study notes:
- The partitioning policy is simple block decomposition with front-loaded remainder handling.
- Because row blocks are contiguous, `c` writes are cache-friendly and source/disassembly views stay easy to interpret.
