# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace.h

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace.h`
- Central trace header: defines `iwl_trace_data()` to suppress sensitive/important TX payload tracing, `iwl_rx_trace_len()` to trim RX MPDU captures to header-only for data frames, includes all trace subheaders, and provides no-op trace macro fallbacks when device tracing is disabled.
- Integration role is the policy layer for all tracepoint families. Risks/study points: EAPOL detection is heuristic and explicitly allowed to have false positives, RX trimming depends on `trans->conf.rx_mpdu_cmd` and `rx_mpdu_cmd_hdr_size`, and compile-time stubbing replaces tracepoint definitions entirely when tracing is off.
