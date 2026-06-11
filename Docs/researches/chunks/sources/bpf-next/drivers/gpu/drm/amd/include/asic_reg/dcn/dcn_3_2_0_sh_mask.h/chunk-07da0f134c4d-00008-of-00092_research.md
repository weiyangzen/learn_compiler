## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines `#define` constants for register field shifts and masks, not executable logic. The visible region covers MPCC output gamut remap tail fields, then large blocks for MPC MPCC MCM instances `0`, `1`, and part of `2`.

Important symbol families:
- `MPCC_OGAM3_MPC_GAMUT_REMAP_*`: 16-bit packed gamut remap matrix coefficients, with low/high halfword fields such as `C11_B`, `C12_B`, etc.
- `MPCC_MCM{0,1,2}_MPCC_MCM_SHAPER_*`: shaper LUT mode, offsets, scales, LUT index/data/write-enable, and RAM A/B region programming.
- `MPCC_MCM{0,1,2}_MPCC_MCM_3DLUT_*`: 3D LUT mode/index/data, 30-bit data path, read/write control, output normalization, offsets, and scales.
- `MPCC_MCM{0,1,2}_MPCC_MCM_1DLUT_*`: 1D LUT mode/select/PWL control, LUT access, RAM A/B start/end/slope/base/offset and region definitions.
- `MPCC_MCM{0,1}_MPCC_MCM_MEM_PWR_CTRL`: memory power control/status fields for shaper, 3DLUT, and 1DLUT memory blocks.

The pattern is consistent: each hardware field has a `__SHIFT` constant and a corresponding `_MASK`. Most LUT region registers pack two regions per 32-bit register: region `N` uses shift `0x0`/`0xc`, region `N+1` uses shift `0x10`/`0x1c`, with masks like `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.

Dependencies are implicit C preprocessor consumers in the AMD DRM display driver. This file likely pairs with address headers and register-access helper macros elsewhere that combine register addresses with these shift/mask definitions. No includes, types, functions, or runtime dependencies are visible in this chunk.

Integration role: these constants form the ABI-facing hardware programming contract for DCN 3.2 display color-management blocks. Driver code can use them to write exact bitfields for shaper LUTs, 3D LUTs, 1D LUTs, gamut remap coefficients, and memory power states across multiple MPCC MCM instances.

Risks:
- This is hardware-spec data; a wrong mask or shift silently programs incorrect display pipeline state.
- The repeated instance blocks are near-duplicates, so copy/generation drift between `MCM0`, `MCM1`, and `MCM2` is a real maintenance risk.
- Several masks use `L` suffix constants; consumers should avoid signed-width assumptions and use the project’s established register macros.
- The chunk starts and ends mid-file, including a truncated final `MPCC_MCM2...` definition, so completeness cannot be assessed here.

Study notes: read this file as a register map, not as normal C logic. Track naming as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The MCM blocks expose a full color-management path: shaper LUT before 3D LUT, then 1D LUT, with double-buffered RAM A/B region programming and per-channel RGB fields.
