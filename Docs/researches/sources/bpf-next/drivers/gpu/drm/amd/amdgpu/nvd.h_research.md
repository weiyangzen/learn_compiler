# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nvd.h

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nvd.h`
Purpose: central PM4/Navi packet header defining command packet formats, opcodes, and bitfield encoders used to build GPU command streams.

Important symbols/configuration: `PACKET0/2/3`, `CP_PACKET_GET_*` decoders, and a very large opcode/field catalog for `PACKET3_*` commands such as `WRITE_DATA`, `WAIT_REG_MEM`, `INDIRECT_BUFFER`, `COPY_DATA`, `EVENT_WRITE`, `RELEASE_MEM`, `ACQUIRE_MEM`, and register-set ranges like `PACKET3_SET_SH_REG_START/END`. The macros encode raw register protocol details, including address shifting, cache policy, temporal hints, VMID, and interrupt modes.

Dependencies/integration: pure macro header, but it assumes the usual AMD register-field helpers exist (`REG_SET`, `REG_SET_FIELD`). It is ABI-relevant because every caller emits hardware-facing DWORD layouts from these definitions.

Risks/study notes: duplicated semantic fields appear with both legacy and newer naming styles; mistakes in shift/mask selection would silently generate bad command streams. Some macros share opcodes (`PACKET3_INDIRECT_BUFFER` and `PACKET3_COND_INDIRECT_BUFFER` both `0x3F`), so correctness depends on packet payload interpretation outside this file.
