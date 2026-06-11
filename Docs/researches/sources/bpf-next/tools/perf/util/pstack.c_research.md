# Research: sources/bpf-next/tools/perf/util/pstack.c

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/pstack.c`
- Purpose: tiny fixed-capacity stack of opaque pointers.
- Important symbols: `pstack__new/delete/empty/remove/push/peek`; internal representation is flexible-array `entries[]` with `top` and `max_nr_entries`.
- Dependencies/config: only basic libc plus perf debug logging.
- Integration role: utility container for other perf subsystems that need lightweight pointer LIFO storage without generic collection overhead.
- Risks: overflow and remove-miss are only logged, not surfaced to caller; `unsigned short` caps capacity and index space; no thread-safety.
- Study notes: `pstack__remove()` preserves order with `memmove()`, so this is stack-like storage with arbitrary deletion support.
