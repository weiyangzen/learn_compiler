# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-ucode.h

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-ucode.h`
- Adds trace events for firmware/uCode event-log streaming: continuous event records and wrap notifications. Payload is minimal and mirrors FW log fields (`time`, `data`, `ev`, wrap counters).
- Integration role is specialized firmware-event observability separate from generic RX/IO tracing. Risks/study points: format strings assume the FW event ABI shape and are primarily for operator/debug consumption rather than programmatic parsing.
