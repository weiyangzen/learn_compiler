# Research: sources/bpf-next/drivers/infiniband/core/cma_trace.c

Source group: `group-001965-75400ad5fcf5`
Grouped report: `Docs/researches/groups/group-001965-75400ad5fcf5_research.md`

## `sources/bpf-next/drivers/infiniband/core/cma_trace.c`
Minimal tracepoint instantiation unit for CMA. Its only job is to define `CREATE_TRACE_POINTS` and include `cma_trace.h` so the trace events become real definitions in one translation unit.

Important symbols and configuration:
- `#define CREATE_TRACE_POINTS`
- Includes `cma_priv.h` and `cma_trace.h`.

Dependencies and integration role:
- Pairs with `cma_trace.h`; all `trace_cm_*` calls in `cma.c` resolve through this compilation unit.

Risks and study notes:
- Low logic risk; the main thing to remember is that only one C file should define `CREATE_TRACE_POINTS` for a given trace header.
