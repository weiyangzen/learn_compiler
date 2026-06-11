# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/trace-data.h

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/trace-data.h`
Defines the data-plane tracepoint `trace_iwlmei_sap_data()` when `CONFIG_IWLWIFI_DEVICE_TRACING` is enabled, plus `enum iwl_sap_data_trace_type` and `iwlmei_sap_data_offset()` to strip protocol headers before recording payloads. It depends on `sap.h`, skb helpers, and kernel tracepoint infrastructure.

Its role is observability for RX-to-air, TX-from-air, dropped RX, and DHCP mirror flows without affecting production builds when tracing is off. Study note: the offset logic intentionally differs by trace type, so any SAP header layout change must stay synchronized with this helper.
