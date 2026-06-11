## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a pure register-field definition slice for AMD DCN 3.2.0 display hardware. It provides `#define` macros for bit `__SHIFT` and `__MASK` values, grouped by `addressBlock` comments, so driver code can pack/unpack MMIO register fields without hardcoding bit positions. The chunk starts mid-stream (`TS_MASK` and `CM1_...`) and ends mid-definition (`MPCC1_MPCC_MOVABLE_CM_LOCATION_CONTROL...`), so it is only a partial view of the header.

Important visible symbol groups:
- `CM1_`, `CM2_`, `CM3_`: color-management blocks for different DPP pipes. They cover post-CSC, gamut remap, bias, gamma correction (`CM_GAMCOR_*`), LUT index/data/control, piecewise-linear region tables (`RAMA_REGION_*`, `RAMB_REGION_*`), HDR multiplier, memory power control/status, dealpha, coefficient format, and debug access.
- `DPP_TOP1_`, `DPP_TOP2_`, `DPP_TOP3_`: per-pipe top-level controls for clock gating, soft reset, CRC capture, and host read throttling.
- `CNVC_CFG2_` / `CNVC_CFG3_`: pixel-format conversion and pre-processing controls, including surface format selection, expansion/clamp/crossbar options, FP bias/scale, color keying, alpha LUT, pre-dealpha/realpha, pre-CSC matrices, and pre-degamma.
- `CNVC_CUR2_` / `CNVC_CUR3_`: cursor control, colors, and cursor FP scale/bias.
- `DSCL2_` / `DSCL3_`: scaler programming, including coefficient RAM selection/data, tap counts, 2-tap sharpening, scale ratios/init phases, overscan, recout/mpc sizes, line-buffer format/partitioning, memory power, and output buffer control.
- `MPCC0_` / `MPCC1_`: MPC compositor controls for source selection, blending mode, stereo/multiplexing state, gains, background color, memory power, and status.

Dependencies and integration role: this header is not executable logic; it is an ABI-adjacent hardware contract consumed by display driver code that also knows the corresponding register addresses. The repeated per-instance naming (`...1`, `...2`, `...3`, `MPCC0`, `MPCC1`) suggests the same programming model is replicated across hardware pipes, letting common driver code select an instance and apply the same field macros against different register bases.

Risks:
- Because this file encodes exact hardware bitfields, any wrong mask/shift or use of the wrong instance family can silently corrupt display programming.
- The heavy repetition across `CM2/CM3`, `DSCL2/DSCL3`, etc. makes copy/paste or generator drift hard to spot in review.
- Several registers expose `*_UPDATE_PENDING`, `*_CURRENT`, power-state, and debug fields; callers likely need correct sequencing and polling semantics from surrounding code, but that logic is not visible here.
- This chunk begins and ends mid-definition, so local oddities should not be over-interpreted as standalone errors.

Study notes:
- Read this as a schema, not algorithmic code: each macro pair tells you where a field lives and how wide it is.
- The `RAMA_REGION_*` / `RAMB_REGION_*` series encode piecewise gamma segments in paired region registers, useful for understanding how the hardware LUT/PWL format is laid out.
- `addressBlock` comments are the main map for orientation; they delineate functional units better than the raw macro names.
- For later analysis, pair this header with the matching register-address header and the DCN display programming code that writes these fields.
