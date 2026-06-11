# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-data.h

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-data.h`
- Defines trace events for raw TX TB payload capture (`iwlwifi_dev_tx_tb`) and RX payload tail capture (`iwlwifi_dev_rx_data`). Payload copying is conditional on `iwl_trace_data(skb)` for TX and `start < len` for RX.
- Integration role is structured binary data tracing complementary to message logging. Risks/study points: these events can copy arbitrary frame bytes into trace buffers, but TX intentionally suppresses “important”/EAPOL-like data through `iwl_trace_data()` logic defined elsewhere.
