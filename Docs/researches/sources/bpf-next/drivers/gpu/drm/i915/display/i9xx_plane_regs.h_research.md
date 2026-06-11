# Research: sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_plane_regs.h

Source group: `group-001645-a16cea71a28b`
Grouped report: `Docs/researches/groups/group-001645-a16cea71a28b_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_plane_regs.h`
- Purpose: register and bitfield definitions for i9xx-family primary plane programming.
- Important symbols/configuration: register address macros for control, address/surface, stride, position, size, tile/linear offsets, live-surface state, CHV `PRIM*` registers, and all related control bits such as `DISP_ENABLE`, format encodings, tiling, async flip, rotation, mirror, gamma/CSC, and field-prep helpers.
- Dependencies: `intel_display_reg_defs.h` for `_MMIO_*`, `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP`.
- Integration role: this header is the hardware contract consumed heavily by `i9xx_plane.c` for both programming and state readout.
- Risks: bit positions intentionally alias across generations/features (`DISP_ROTATE_180` vs `DISP_ALPHA_TRANS_ENABLE`, `DISP_PIPE_CSC_ENABLE` vs pipe select bits), so callers must gate usage by platform exactly as the C file does.
- Study notes: this file is the best quick reference for understanding how `i9xx_plane_ctl()` maps DRM formats and plane state into register values.
