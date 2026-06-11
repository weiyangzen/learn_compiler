## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a partial view of a generated-style AMD DCN 3.5.0 register shift/mask header. It contains only C preprocessor `#define`s for MPCC MCM color-management register bitfields, mainly `MPCC_MCM1`, `MPCC_MCM2`, and the beginning of `MPCC_MCM3`; there are no functions, structs, includes, or executable logic visible.

Important symbols/configuration:
- `*_SHIFT` macros define bit positions.
- `*_MASK` macros define the corresponding register bit masks, generally with `L` integer suffixes.
- Visible blocks cover shaper LUT control/data, shaper RAMA/RAMB region programming, 3D LUT mode/index/data/control/output normalization and RGB offsets/scales, 1D LUT control/data/RAMA/RAMB programming, and memory power control.
- Region definitions repeat in pairs such as `REGION_0_1` through `REGION_32_33`, packing two regions into one register: lower region fields commonly use shifts `0x0` and `0xc`, upper region fields use `0x10` and `0x1c`.
- Per-channel control appears as separate `B`, `G`, and `R` macros for start/end/base/slope/offset values.
- Memory power control fields cover shaper, 3DLUT, and 1DLUT force/disable/low-power/state fields.

Dependencies and integration role:
- This header is intended for low-level AMD DRM/DCN register programming code that composes, masks, or extracts hardware register fields.
- It likely pairs with register address definitions and register access helpers elsewhere, but those are not visible in this chunk.
- The visible macros form part of the hardware/software ABI for DCN 3.5.0 MMIO programming: wrong masks or shifts would directly affect GPU display color pipeline behavior.

Risks:
- The chunk starts mid-definition (`FT      0x10`) and ends truncated (`#define MPCC_MCM3_M`), so this is not a complete file view.
- The repetition makes copy/paste or generator errors hard to spot; `MPCC_MCM1`, `MPCC_MCM2`, and `MPCC_MCM3` appear structurally similar, so small inconsistencies could be significant.
- Some names naturally produce awkward forms like `WRITE_EN_MASK_MASK`; consumers must use the exact generated macro names.
- Hardware bitfield mistakes here could misprogram LUTs, color transforms, or memory power state, causing display corruption or power-management bugs.

Study notes:
- Treat this file as hardware description data, not hand-written control flow.
- Learn the naming pattern first: `INSTANCE_REGISTER__FIELD_{SHIFT|MASK}`.
- Region-pair registers consistently encode LUT offset and number of segments for two adjacent regions.
- The main visible functional areas are shaper LUT, 3DLUT, 1DLUT, RAMA/RAMB banks, RGB channel parameters, and LUT memory power control.
