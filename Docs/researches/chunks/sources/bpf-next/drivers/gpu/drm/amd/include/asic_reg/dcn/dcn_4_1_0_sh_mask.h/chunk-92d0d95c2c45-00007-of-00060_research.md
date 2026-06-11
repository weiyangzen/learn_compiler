## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
This chunk is a generated bitfield-definition header for AMD DCN 4.1.0 display hardware. It contains only preprocessor macros of the form `BLOCK__FIELD__SHIFT` and `BLOCK__FIELD_MASK`, used to pack/unpack MMIO register values for several display-pipeline blocks. The chunk begins mid-file and mid-macro, so it is clearly a partial view.

Important visible symbol families:
- `CM2_CM_GAMCOR_*` and `CM3_CM_GAMCOR_*`: large tables for gamma-correction region programming, with repeated `RAMA`/`RAMB` region descriptors (`*_REGION_N_M`), per-channel start/base/slope/end controls, LUT index/data/control, HDR multiplier, memory power control, and coefficient/dealpha format bits.
- `DPP_TOP2_*` and `DPP_TOP3_*`: top-level DPP control, soft reset, CRC capture, host-read throttling.
- `CNVC_CFG3_*`: pixel-format and format-conversion control, bias/scale registers, color keyer, alpha LUT, pre-dealpha, pre-CSC matrix coefficients, pre-degamma, and pre-realpha.
- `CM_CUR3_*`: cursor enable/mode/color programming and cursor matrix coefficients.
- `DSCL3_*`: scaler configuration, coefficient RAM access, tap counts, ratios/init phases, overscan/recout sizing, line-buffer setup, memory power, OBUF control, EASF sharpening/ringing-estimation controls, and `ISHARP` LUT/PWL tuning.
- `MPCC0_*` through `MPCC3_*`, `MPC_*`, and `MPCC_OGAM0_*`: multi-plane composition/compositor selection, blending, status, CRC, update-locking, background color, 3DLUT front-end config, and MPCC output gamma programming.

Dependencies and integration role:
- This header has no code-level dependencies beyond the C preprocessor, but it is meant to be paired with matching register-address headers and register read/write helpers elsewhere in the driver.
- The integration role is ABI-adjacent hardware programming: driver code uses these constants to set exact bit positions for display pipe instances (`2`, `3`, `MPCC0`-`MPCC3`) without hardcoding literals in logic.
- Repetition across instances is the main structure: identical logical blocks are duplicated with instance-specific prefixes, which lets common programming code target different hardware pipes.

Risks visible from the chunk:
- High copy/paste and instance-selection risk: `CM2` vs `CM3`, `DPP_TOP2` vs `DPP_TOP3`, and `MPCC0`-`MPCC3` macros differ mostly by prefix, so using the wrong family would silently program the wrong block.
- Bitfield-width sensitivity: many fields use non-round widths (`0x0003FFFFL`, `0x07FFFFFFL`, `0x0007FFFFL`), so callers must mask and shift carefully to avoid truncation or overflow.
- Update sequencing matters: many blocks expose `*_UPDATE_PENDING`, `*_CURRENT`, lock-set, reset, CRC, and memory-power state bits, which suggests register writes are not always immediately active.
- The chunk is partial; it ends inside `MPCC_OGAM0_MPCC_OGAM_RAMA_START_CNTL_R_MASK`, so any study or tooling built from this excerpt alone will be incomplete.

Study notes:
- The header is best read as a hardware map, not logic. Group by prefix first (`CM`, `CNVC`, `DSCL`, `DPP_TOP`, `MPC/MPCC`) and then by repeated register families (`CONTROL`, `*_MODE`, `*_LUT_*`, `*_MEM_PWR_*`, `*_CRC_*`).
- `__SHIFT` and `_MASK` pairs are the core contract. Any code using this file likely follows a standard pattern like `(value << SHIFT) & MASK` and `(reg & MASK) >> SHIFT`.
- The visible naming strongly suggests a display pipeline flow of conversion -> color/scaling/cursor -> composition -> output gamma, with per-pipe duplication and explicit power/CRC/update instrumentation.
