# Research: sources/binutils-gdb/sim/common/cgen-par.h

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-par.h`
- Purpose: declarations and data structures for CGEN deferred write queues.
- Important symbols/config: `enum cgen_write_queue_kind`; `CGEN_WRITE_QUEUE_ELEMENT`; fixed-size `CGEN_WRITE_QUEUE` with size `64 * 4`; enqueue macros and function declarations.
- Dependencies/integration: included by CPU state and semantic code; consumed by `cgen-par.c`.
- Risks: fixed queue sizing is heuristic and overflow is fatal; union layout is broad and type discipline matters.
- Study notes: this header defines the serialization format for deferred register/memory/PC writes.
