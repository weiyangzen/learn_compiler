# Research: sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_disp_regs.h

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_disp_regs.h`
- Purpose: register map and bitfield definitions for the ZynqMP display controller, blender, AV buffer manager, and audio mixer blocks.
- Important symbols: blender CSC/output/layer control registers; AV buffer format/channel/output/clock/reset/scaling registers; audio mixer/channel status/reset registers.
- Dependencies: only `linux/bits.h`.
- Integration role: central ABI for MMIO programming in `zynqmp_disp.c` and audio code.
- Risks: this is hardware ABI surface; wrong constants would corrupt low-level behavior. There is a probable typo preserved from hardware naming in macros like `ZYNQMP_DISP_AV_BUF_LIVD_*`.
- Study notes: format constants encode both non-live memory formats and live bus formats, so this header is key for understanding the translation tables.
