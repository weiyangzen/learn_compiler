# Research: sources/bpf-next/kernel/trace/pid_list.c

Source group: `group-003943-96d48d22018e`
Grouped report: `Docs/researches/groups/group-003943-96d48d22018e_research.md`

## `sources/bpf-next/kernel/trace/pid_list.c`

- Purpose: implementation of a sparse PID membership structure used by tracing filters, optimized for lockless reads and bounded allocation churn.
- Important symbols/config:
  - Core operations: `trace_pid_list_is_set()`, `trace_pid_list_set()`, `trace_pid_list_clear()`, `trace_pid_list_next()`, `trace_pid_list_first()`, `trace_pid_list_alloc()`, `trace_pid_list_free()`.
  - Internal helpers manage chunk caches: `get_upper_chunk()`, `get_lower_chunk()`, `put_upper_chunk()`, `put_lower_chunk()`, `pid_list_refill_irq()`.
  - PID addressing logic: `pid_split()` and `pid_join()` mirror constants from `pid_list.h`.
- Dependencies/integration:
  - Uses `seqcount_raw_spinlock_t` plus `raw_spinlock_t`: readers retry without taking the lock; writers serialize updates.
  - Uses `irq_work` to refill free chunk caches outside scheduler/runqueue-locked contexts.
  - Included by trace PID filtering code in `ftrace.c`.
- Risks:
  - `trace_pid_list_set()` can fail with `-ENOMEM` if caches are empty before async refill completes.
  - `trace_pid_list_next()` scans the sparse hierarchy under raw spinlock; large sparse searches may be expensive.
  - Correctness depends on every mutation being wrapped by `write_seqcount_begin/end`.
- Study notes:
  - This is effectively a three-level sparse bitmap for 30-bit PIDs, with reusable chunk pools to avoid allocation in sensitive contexts.
  - Read-path shape is simple: split PID, read `upper[upper1]`, then `data[upper2]`, then test a bit.
