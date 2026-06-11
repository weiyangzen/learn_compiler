# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_cmds.c

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_cmds.c`
- Purpose: packet-construction layer for HFI commands, including per-HFI-version property packetization differences.
- Important symbols: generic builders (`pkt_sys_*`, `pkt_session_cmd`, `pkt_session_{init,etb,ftb,flush,get_property,set_property}`), version switch `pkt_set_version()`, and specialized per-version helpers `pkt_session_set_property_{1x,3xx,4xx,6xx}()`.
- Dependencies/integration: consumes HFI constants/structs from `hfi_helper.h` and emits binary packet layouts defined in `hfi_cmds.h`; called by the lower transport layer when sending commands to firmware.
- Risks/study notes: this file is highly ABI-sensitive; size arithmetic over flexible-array packets is easy to get wrong, and many properties are version-gated or unsupported, so behavior changes materially across firmware generations.
