# Research: sources/bpf-next/drivers/gpu/drm/amd/include/atomfirmwareid.h

Source group: `group-001572-7c242f0605bc`
Grouped report: `Docs/researches/groups/group-001572-7c242f0605bc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/atomfirmwareid.h`
- Purpose: symbolic IDs for ATOM master data-table and command-table entries.
- Important symbols/configuration: `enum atom_master_data_table_id` names the driver-visible data tables (`FIRMWARE_INF`, `VRAM_INF`, `INTEGRATED_SYS_INF`, etc.); `enum atom_master_command_table_id` names callable command tables (`ASIC_INIT`, `SET_PIXEL_CLOCK`, `PROCESS_AUX_CHANNEL_TRANSACTION`, etc.).
- Dependencies/integration role: intended to pair with the master table layouts in `atomfirmware.h`; consumers can use these IDs as source-level selectors instead of hard-coding slot numbers.
- Risks: enum order is effectively part of the interface contract because it mirrors table ordering. Any reorder would desynchronize code from the binary master-table layout. There is also a preserved spelling typo in `VBIOS_CMD_TBL_ID__EXTENAL_ENCODER_CONTROL`; code must match the shipped symbol.
- Study notes: use this as the compact index after learning the actual table/member names in `atomfirmware.h`.
