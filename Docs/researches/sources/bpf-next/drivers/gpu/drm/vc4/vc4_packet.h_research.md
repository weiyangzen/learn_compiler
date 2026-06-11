# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_packet.h

Source group: `group-001821-8103c694ff4e`
Grouped report: `Docs/researches/groups/group-001821-8103c694ff4e_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_packet.h`
- Purpose: central VC4/V3D packet ABI header for command list opcodes, fixed packet sizes, tile-buffer/load-store flags, render/bin config bits, and texture descriptor field layouts.
- Important symbols/deps: `enum vc4_packet`, all `VC4_PACKET_*_SIZE` constants, load/store macros, render/bin config macros, `enum vc4_texture_data_type`, `VC4_TEX_P*_*`; depends on [vc4_regs.h] bitfield helpers via `VC4_MASK`, `VC4_GET_FIELD`, `VC4_SET_FIELD`, plus `BIT()`.
- Risks/study notes: the duplicated `VC4_LOADSTORE_FULL_RES_*` block is visible copy/paste debt; these constants are ABI-critical because validator/generator code hardcodes them and packet-size mismatches would corrupt command streams.
