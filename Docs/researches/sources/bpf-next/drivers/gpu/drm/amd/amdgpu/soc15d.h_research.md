# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc15d.h

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc15d.h`
- Purpose: packet-format header for GFX9 command processor PM4/packet3 encoding and some video-engine command opcodes.
- Important symbols/configuration: packet type macros (`PACKET0`, `PACKET2`, `PACKET3`, `PACKETJ`), large opcode catalog (`PACKET3_WRITE_DATA`, `PACKET3_WAIT_REG_MEM`, `PACKET3_INDIRECT_BUFFER`, `PACKET3_RELEASE_MEM`, etc.), field encoders, plus `VCE_CMD_*` and `HEVC_ENC_CMD_*`.
- Dependencies: depends on register/field helper macros like `REG_SET`; otherwise mostly standalone constant definitions.
- Integration role: shared binary-tooling surface for ring emission code, IB construction, firmware command streams, and low-level scheduler/GFX/MM submission logic elsewhere in the driver.
- Risks: this is protocol-defining code; wrong bit packing produces GPU hangs rather than compile failures. Header contains architecture-specific semantic comments, so porting to other IP generations requires care.
- Study notes: treat this file as an ISA-like reference. The `_MASK/_SHIFT`-style encoders document exact wire layout and are useful when decoding dumps or firmware IBs.
