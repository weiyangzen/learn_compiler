# Research: sources/bpf-next/net/smc/smc_tracepoint.h

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/smc/smc_tracepoint.h`
- Purpose: declares SMC trace events for fallback decisions, send/receive payloads, and link-down reporting.
- Important symbols/dependencies: `TRACE_EVENT(smc_switch_to_fallback)`, event class `smc_msg_event`, derived events `smc_tx_sendmsg` / `smc_rx_recvmsg`, and `TRACE_EVENT(smcr_link_down)`. Payloads include socket/link pointers, `net_cookie`, lengths, device names, and call-site pointers.
- Integration/risk/study notes: `smc_msg_event` dereferences `smc->conn.lnk->ibname`, so the trace definition assumes a non-NULL `lnk`. That is worth checking against SMC-D call sites, because other files in this subset use `!smc->conn.lnk` as a valid state.
