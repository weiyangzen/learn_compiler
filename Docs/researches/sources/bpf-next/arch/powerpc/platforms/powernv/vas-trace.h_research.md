# Research: sources/bpf-next/arch/powerpc/platforms/powernv/vas-trace.h

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/vas-trace.h`
Purpose: tracepoint definitions for VAS window open and paste activity. Important events are `vas_rx_win_open`, `vas_tx_win_open`, and `vas_paste_crb`, with payloads focused on task identity, VAS/window ids, notification fields, and paste address.

Dependencies/integration: included with `CREATE_TRACE_POINTS` in `vas-window.c`; `TRACE_INCLUDE_PATH` is pinned to this platform directory, so path correctness matters for build generation. Study note: the trace payload intentionally records configuration-time identifiers rather than full CRB content.
