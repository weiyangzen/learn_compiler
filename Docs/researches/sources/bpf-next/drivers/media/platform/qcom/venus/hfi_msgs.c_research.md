# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_msgs.c

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_msgs.c`
- Purpose: HFI message decode/dispatch layer that maps firmware response packets into core/session state updates, completions, and higher-level callbacks.
- Important symbols: event handlers (`event_seq_changed`, `event_session_error`, `event_release_buffer_ref`), done handlers (`hfi_sys_init_done`, `hfi_session_ftb_done`, etc.), the `handlers[]` dispatch table, and `hfi_process_msg_packet()`.
- Dependencies/integration: depends on packet/message layout headers, `hfi_parser()`, `core->core_ops`, and `inst->ops`; this is the receive-side mirror of `hfi_cmds.c` plus part of driver recovery/version reporting.
- Risks/study notes: parsing is packet-size sensitive and version-aware; `sys_get_prop_image_version()` treats any nonzero `sscanf()` match count as success, so partial matches could silently populate incomplete version data; buffer-done handling also translates HFI flags/picture type into V4L2 buffer flags, making it central to userspace-visible behavior.
