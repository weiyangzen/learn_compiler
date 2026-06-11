# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/trace.h

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/trace.h`
Defines control-plane tracepoints `trace_iwlmei_sap_cmd()` and `trace_iwlmei_me_msg()` behind `CONFIG_IWLWIFI_DEVICE_TRACING`, capturing SAP command bodies and ME message metadata. It depends on `sap.h` and tracepoint macros, and records decoded type/len/seq fields for easier debug.

This is the companion to `trace-data.h`: together they expose both SAP shared-memory commands and MEI transport events. Study note: `iwlmei_me_msg` stores `type` as `u8` even though the source field is `__le32`, which is fine for current enum values but narrows the ABI representation.
