# Research: sources/bpf-next/include/linux/sunrpc/metrics.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/metrics.h`
Purpose: per-procedure client metrics interface for SUNRPC, oriented toward monitoring rather than deep debugging. Important symbols/config: `struct rpc_iostats` fields for op counts, transmissions, bytes, queue/RTT/execute time, and error count; `RPC_IOSTATS_VERS`; `CONFIG_PROC_FS` gated allocation/show/free APIs. Dependencies/integration: updated from RPC task completion paths and surfaced via procfs/sys monitoring. Risks/study notes: these are cumulative counters sampled over time, not reset-on-read statistics; when procfs is disabled, all interfaces collapse to stubs.
