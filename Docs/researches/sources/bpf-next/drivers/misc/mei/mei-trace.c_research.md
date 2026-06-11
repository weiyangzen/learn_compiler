# Research: sources/bpf-next/drivers/misc/mei/mei-trace.c

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/mei-trace.c`
Purpose: defines and exports MEI tracepoints.

Important symbols/configuration:
- `CREATE_TRACE_POINTS` with `mei-trace.h`.
- Exports `mei_reg_read`, `mei_reg_write`, and `mei_pci_cfg_read`.

Dependencies:
- Consumed by transport code that emits tracepoints around register access.

Integration role:
- Runtime instrumentation hook for low-level debugging without changing transport logic.

Risks:
- None substantial; the `__CHECKER__` guard is there for sparse compatibility.

Study notes:
- Pair this with `mei-trace.h` to see actual event payloads and formatting.
