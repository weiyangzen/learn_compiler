# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_trace.h

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_trace.h`
- Purpose: tracepoint definition for RX descriptor decode in `hibmcge`.
- Important symbols: `TRACE_EVENT(hbg_rx_desc, ...)` captures descriptor index, packet length, VLAN, parse mode, and L2/L3/L4 error fields with PCI/dev names.
- Dependencies/integration: used by `hbg_txrx.c` with `CREATE_TRACE_POINTS`; relies on descriptor bitfields from `hbg_reg.h`.
- Risks/study notes: trace schema is effectively tooling ABI for ftrace/perf users; useful for validating descriptor parsing without instrumenting datapath code.
