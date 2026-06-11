# Research: sources/bpf-next/drivers/gpu/drm/radeon/sid.h

Source group: `group-001798-459c34d4996e`
Grouped report: `Docs/researches/groups/group-001798-459c34d4996e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/sid.h`
- Purpose: Southern Islands (SI) Radeon register/bitfield catalog plus PM4/DMA packet encodings. It is a hardware ABI header, not logic.
- Important symbols: chip “golden” `GB_ADDR_CONFIG` constants; SMC/clock/thermal/MMU/MC/display/interrupt register addresses; packet builders `PACKET0`, `PACKET2`, `PACKET3`, `DMA_PACKET`; event opcodes like `VGT_EVENT_INITIATOR`; tiling/layout encodings under `GB_TILE_MODE0`.
- Dependencies: consumers need MMIO helpers and shared packet macros/constants such as `RADEON_PACKET_TYPE0`, `RADEON_PACKET_TYPE3`, and `REG_SET`, which are not defined here.
- Integration role: foundational include for SI-family driver code that programs clocks, VM, interrupts, command processor rings, UVD/VCE, PCIe, and display/audio blocks.
- Risks: extremely low-level and family-specific; many fields are raw shifts/masks with no type safety; some addresses are reused in hardware windows; misuse of packet macros or wrong register family can corrupt hardware state.
- Study notes: read it by subsystem clusters, not linearly: SMC/clocking, thermal/power, VM/MC, display/interrupts, graphics/CP, DMA/UVD/VCE, then packet encodings.
