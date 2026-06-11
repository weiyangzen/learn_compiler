# Research: sources/bpf-next/include/linux/sunrpc/timer.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/timer.h`
Purpose: RPC RTT estimator declarations and inline timeout-history helpers. Important symbols/config: `struct rpc_rtt`, `rpc_init_rtt()`, `rpc_update_rtt()`, `rpc_calc_rto()`, `rpc_set_timeo()`, `rpc_ntimeo()`. Dependencies/integration: used by client transports and task timeout logic. Risks/study notes: timer index 0 is special and bypasses per-timer state; timeout-history capping at 8 shapes retransmission backoff behavior.
