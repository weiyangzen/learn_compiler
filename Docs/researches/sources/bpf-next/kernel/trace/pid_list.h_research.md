# Research: sources/bpf-next/kernel/trace/pid_list.h

Source group: `group-003943-96d48d22018e`
Grouped report: `Docs/researches/groups/group-003943-96d48d22018e_research.md`

## `sources/bpf-next/kernel/trace/pid_list.h`

- Purpose: internal layout/specification for the sparse PID bitmap used by tracing.
- Important symbols/config:
  - Bit partitioning: `UPPER_BITS=8`, `LOWER_BITS=14`, with `UPPER1_SHIFT`, `UPPER2_SHIFT`, `LOWER_MASK`, `UPPER_MASK`.
  - Capacity assumption: `MAX_PID` is `1 << 30`, matching the comment that traceable PIDs fit in 30 bits.
  - Storage types:
    - `union lower_chunk`: one 14-bit slice as a 2 KB bitmask.
    - `union upper_chunk`: array of `UPPER2_SIZE` pointers to lower chunks.
    - `struct trace_pid_list`: top-level `upper[]` table, freelists, lock, seqcount, and refill work item.
  - Allocation tuning: `CHUNK_ALLOC` and `CHUNK_REALLOC`.
- Dependencies/integration:
  - Consumed only by internal tracing code; comments explicitly say not to include directly.
  - Assumptions here drive the algorithms in `pid_list.c`.
- Risks:
  - Layout depends on PID width assumptions and on `BITS_PER_LONG` sizing for bitmap storage.
  - Freelist thresholds are tuning constants; too-small caches increase allocation pressure in hot paths.
- Study notes:
  - The comments are important: they explain the page-table-like design and why freelists exist.
  - Useful mental model: `upper1` picks a second-level table, `upper2` picks a bitmap page, `lower` picks a bit.
