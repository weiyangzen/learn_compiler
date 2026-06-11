# Research: sources/binutils-gdb/sim/common/cgen-par.c

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-par.c`
- Purpose: implementation of the CGEN deferred write queue used for parallel/write-after execution models.
- Important symbols/config: many `sim_queue_*_write` helpers; executor `cgen_write_queue_element_execute`; overflow hook `cgen_write_queue_overflow`.
- Dependencies/integration: writes are stored in `CPU_WRITE_QUEUE(cpu)` and later committed via queue element execution; memory commits use `SETMEM*` helpers from `cgen-mem.h`.
- Risks: queue overflow aborts; write queue element types must stay synchronized with `cgen-par.h`; no recovery path on invalid kind.
- Study notes: even if a target does not use parallel execution today, these APIs define the generic buffering strategy.
