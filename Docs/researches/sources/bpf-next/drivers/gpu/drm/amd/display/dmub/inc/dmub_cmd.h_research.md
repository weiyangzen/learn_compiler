# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/inc/dmub_cmd.h

Source group: `group-001448-d09fea3756f6`
Grouped report: `Docs/researches/groups/group-001448-d09fea3756f6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/inc/dmub_cmd.h`
Purpose: master DMUB driver/firmware ABI header. It defines the packed mailbox, GPINT, shared-state, firmware-metadata, trace, boot-status, and ringbuffer contracts, with `DMUB_RB_CMD_SIZE == 64` and `union dmub_rb_cmd` / `union dmub_rb_out_cmd` as the top-level wire formats. Important symbols include `struct dmub_cmd_header`, `enum dmub_cmd_type`, `enum dmub_gpint_command`, `struct dmub_fw_meta_info`, `union dmub_fw_boot_status`, `union dmub_fw_boot_options`, the PSR/Replay/ABM/FAMS2/LSDMA/DPIA command payloads, and the inline `dmub_rb_*` helpers. Dependencies are Linux types/string/delay headers plus `atomfirmware.h` for VBIOS payload structs; integration-wise this is the single source of truth for all host<->DMUB messaging visible here. Main risks are ABI fragility from `#pragma pack`, bitfields, versioned/legacy/v1/v2 layouts, fixed 64-byte payload budgeting, and explicit “stable ID” comments that mean field/order reuse would break compatibility; study this file starting from `dmub_cmd_header`, command enums, then `union dmub_rb_cmd`, then the ringbuffer helpers at the end.
