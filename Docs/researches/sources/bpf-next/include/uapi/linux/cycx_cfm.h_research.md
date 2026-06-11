# Research: sources/bpf-next/include/uapi/linux/cycx_cfm.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/cycx_cfm.h`
Purpose: firmware image format definitions for Cyclades CYCX WAN adapters and bootloader command constants. Important symbols: signature/version/image-size constants, firmware commands `GEN_*`, adapter IDs `CYCX_*`, firmware metadata structs `cycx_fw_info`, `cycx_firmware`, and `cycx_fw_header`. Dependencies/integration: used by firmware loaders that validate a CFM image and then push reset/data/code blobs to the board. Risks/study notes: on-disk layout is fixed-width and packed only by convention, so tooling must preserve struct compatibility; comments note only 2X support is relevant despite extra adapter IDs.
