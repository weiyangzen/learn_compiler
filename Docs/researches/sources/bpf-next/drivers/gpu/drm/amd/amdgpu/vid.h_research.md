# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vid.h

Source group: `group-001367-c8fa83507eb0`
Grouped report: `Docs/researches/groups/group-001367-c8fa83507eb0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vid.h`

- Purpose: VI-era hardware definition header containing register-instance offsets, PM4 packet encodings, VCE/HEVC command opcodes, and raster-config bitfield helpers.
- Important symbols: instance offsets such as `SDMA1_REGISTER_OFFSET`, `CRTC*`, `DIG*`, `AUD*`, `HPD*`; PM4 helpers `PACKET0`, `PACKET2`, `PACKET3`, `PACKET3_COMPUTE`, and the large set of `PACKET3_*` opcodes/field macros; `VCE_CMD_*` and `HEVC_ENC_CMD_*`; raster masks like `RB_MAP_PKR0_MASK`, `SE_PAIR_MAP_MASK`.
- Dependencies: macros assume surrounding AMDGPU infrastructure such as `REG_SET`; many values are ABI-like hardware encodings consumed by command submission and queue-management code.
- Integration role: this file is effectively part of the command processor ABI. KFD/AMDGPU queue, packet, and ring code can build binary PM4/VCE command streams from these definitions.
- Risks: dense magic-number bitfields are easy to misuse, and a wrong shift/mask produces malformed command packets rather than compile-time failures; the header is long-lived compatibility surface, so small changes can break firmware/hardware interpretation.
- Study notes: group the file mentally into three regions: instance offsets, PM4 packet language, and raster/VCE helpers. The PM4 macro block is the most important for command-stream research.
