# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace.c

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace.c`
- Materializes tracepoints by defining `CREATE_TRACE_POINTS`, exports selected tracepoint symbols, and implements `__trace_iwlwifi_dev_rx()`, which splits RX tracing into header-limited and tail-data events using `iwl_rx_trace_len()`.
- Integration role is the compilation unit that binds the trace headers into real tracepoints. Risks/study points: the `__CHECKER__` guard avoids sparse issues, and RX tracing deliberately emits a second event only when the header-only trace length is shorter than the total packet.
