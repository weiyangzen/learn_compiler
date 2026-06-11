# Research: sources/bpf-next/drivers/gpu/drm/amd/include/mes_v11_api_def.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/mes_v11_api_def.h`
Purpose: firmware-facing API definition for MES v11 scheduling commands. It specifies packed command frame layouts, opcodes, logging structures, and scheduler configuration payloads.

Important symbols/configuration: `#pragma pack(push, 4)`, `MES_API_VERSION 1`, fixed `API_FRAME_SIZE_IN_DWORDS = 64`, `MES_SCH_API_OPCODE`, `MES_API_HEADER`, queue/priority enums, logging structures, and unions like `MESAPI_SET_HW_RESOURCES`, `MESAPI__ADD_QUEUE`, `MESAPI__REMOVE_QUEUE`, `MESAPI__RESET`, `MESAPI__MISC`.

Dependencies: hardware/firmware ABI only; consumers must serialize these unions into command rings exactly as laid out. Uses fixed-width integer types and bitfields heavily.

Integration role: driver-to-MES submission format for queue lifecycle, scheduling policy, suspension/resume/reset, debug VMID programming, GDS programming, misc register/GART operations, and logging buffer setup.

Risks/study notes: layout sensitivity is extreme because commands are ring-buffer frames interpreted by firmware. The fixed `max_dwords_in_api[64]` arrays show each union doubles as a raw packet buffer. Bitfields, packing, and comments about single-frame sizing are part of the ABI. v11 also uses older pointer conventions and fewer timestamps/diagnostic fields than v12.
