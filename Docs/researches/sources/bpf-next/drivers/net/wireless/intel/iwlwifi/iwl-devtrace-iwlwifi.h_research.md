# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-iwlwifi.h

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-iwlwifi.h`
- Declares higher-level device tracepoints for host commands, RX packets, TX descriptors/frame fragments, and uCode event log records. It serializes hcmd headers plus TB payloads, and TX tracing splits `buf0` from the rest of the skb based on `hdr_len`/`iwl_trace_data()`.
- Integration role is protocol-aware tracing above raw IO. Risks/study points: hcmd assembly walks `IWL_MAX_CMD_TBS_PER_TFD`, RX stores a WIDE_ID plus captured bytes, and TX may capture frame payload beyond headers unless `iwl_trace_data()` suppresses it.
