# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_cmds.h

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_cmds.h`
- Purpose: HFI command IDs and the on-wire C struct layouts used to serialize command packets.
- Important symbols: command IDs (`HFI_CMD_*`) and packet structs such as `hfi_sys_init_pkt`, `hfi_session_set_property_pkt`, `hfi_session_fill_buffer_pkt`, `hfi_session_release_buffer_pkt`, and `hfi_sfr`.
- Dependencies/integration: shared contract between packet-building code and the firmware transport; `hfi_cmds.c` fills these layouts directly.
- Risks/study notes: flexible-array fields and packet-size fields are central; this header should be read alongside the builders to verify exact binary framing.
