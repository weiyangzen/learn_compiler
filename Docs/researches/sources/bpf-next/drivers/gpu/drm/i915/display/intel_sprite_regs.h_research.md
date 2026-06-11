# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite_regs.h

Source group: `group-001668-e1934a77644c`
Grouped report: `Docs/researches/groups/group-001668-e1934a77644c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite_regs.h`
- Purpose: register map and bitfield definitions for sprite/overlay hardware across legacy DVS, IVB/HSW sprite, and VLV/CHV sprite blocks.
- Important symbols: control registers (`DVSCNTR`, `SPRCTL`, `SPCNTR`), stride/position/size/surface/offset registers, scaling registers, gamma tables, VLV color-range controls, and CHV pipe-B CSC registers.
- Configuration details: macros encode generation-specific format fields, tiling bits, rotation bits, color-key bits, gamma enable/disable bits, and YUV encoding/range selection. CHV CSC fields define signed fixed-point coefficient/offset/clamp packing.
- Dependencies: `intel_display_reg_defs.h` for `_MMIO`, `_PIPE`, `REG_FIELD_PREP`, `REG_BIT`, `REG_GENMASK`, and plane/pipe enums used in the VLV/CHV addressing macros.
- Integration role: this header is the ABI between sprite programming code and actual display-engine register layouts; `intel_sprite.c` builds control words and writes these MMIO locations.
- Risks: many fields are generation-specific but similarly named; using the wrong macro family would silently misprogram hardware. The VLV/CHV macros rely on plane-index arithmetic (`PLANE_SPRITE0`) and are especially easy to misuse.
- Study notes: read this alongside the three `*_sprite_ctl()` implementations and the `*_update_arm()` functions to see exactly how software-level plane state becomes register values.
