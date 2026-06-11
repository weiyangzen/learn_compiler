# Research: sources/bpf-next/drivers/infiniband/core/cm_trace.c

Source group: `group-001964-de7cd614207c`
Grouped report: `Docs/researches/groups/group-001964-de7cd614207c_research.md`

## `sources/bpf-next/drivers/infiniband/core/cm_trace.c`
- `Purpose:` Tracepoint instantiation unit for CM tracing.
- `Important symbols/configuration:` Defines `CREATE_TRACE_POINTS` before including `cm_trace.h`, which causes the tracepoint definitions declared in the header to emit storage here.
- `Dependencies:` Includes `<rdma/rdma_cm.h>`, `cma_priv.h`, and `cm_trace.h`.
- `Integration role:` Required one-time compilation unit so the `TRACE_EVENT` declarations in `cm_trace.h` become real tracepoints usable by tracing/eBPF tooling.
- `Risks and study notes:` No runtime logic; the notable detail is naming mismatch in comments/header (`RDMA Connect Manager`) versus this file’s use in IB CM tracing infrastructure.
