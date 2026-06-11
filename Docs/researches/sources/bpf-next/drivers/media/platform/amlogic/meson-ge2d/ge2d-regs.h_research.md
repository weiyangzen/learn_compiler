# Research: sources/bpf-next/drivers/media/platform/amlogic/meson-ge2d/ge2d-regs.h

Source group: `group-002179-dc943e173624`
Grouped report: `Docs/researches/groups/group-002179-dc943e173624_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/meson-ge2d/ge2d-regs.h`
- Purpose: Register and bitfield definitions for the Meson GE2D 2D graphics engine.
- Important symbols/config: Covers global control (`GE2D_GEN_CTRL*`), source/destination clip/window/canvas registers, ALU blending/logic helpers, scaler/matrix registers, and format/color-map encodings used to map V4L2 pixel formats into hardware.
- Dependencies/integration: `ge2d.c` depends on these macros for direct regmap writes and for `FIELD_PREP`-based packing. The `GE2D_ALU_*` helper macros are especially central to copy/blend semantics.
- Risks/study notes: Many fields are reused across different modes, so register meanings are mode-sensitive. The header exposes scaling/matrix registers, but the current driver comments say scaling/colorspace conversion are not yet implemented.
