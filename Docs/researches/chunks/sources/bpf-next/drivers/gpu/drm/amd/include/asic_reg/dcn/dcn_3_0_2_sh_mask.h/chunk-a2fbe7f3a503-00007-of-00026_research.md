## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

This chunk is a register bitfield definition header for AMD DCN 3.0.2 display hardware. It provides preprocessor `__SHIFT` and `MASK` constants for MMIO register fields, grouped by hardware address block. There is no executable logic here; its purpose is to let driver code pack/unpack register values safely and consistently.

Important symbols/configuration visible in this chunk:
- `CM0_*` and `CM1_*`: color-management blocks for two display-pipe instances. The chunk covers gamma/blend-gamma (`CM_BLNDGAM_*`), gamut/gamma correction (`CM_GAMCOR_*`), shaper LUTs, 3D LUT control, HDR multiplier, coefficient format, dealpha, and memory power control/status.
- Region programming follows a repeated schema such as `*_RAMA_REGION_0_1` through `*_REGION_32_33`, with paired fields per register: `*_LUT_OFFSET` and `*_NUM_SEGMENTS`. This strongly suggests piecewise-linear LUT programming across many expansion regions.
- Per-channel start/end/base/slope/offset registers are repeated for `R`, `G`, and `B`, e.g. `*_START_CNTL_*`, `*_START_SLOPE_CNTL_*`, `*_END_CNTL*_*`, `*_OFFSET_*`.
- `DC_PERFMON11_*`: performance monitor counter control/state/interrupt fields for a DPP performance-monitor block.
- `DPP_TOP1_*`: top-level DPP clocking, gating, soft reset, CRC, and host-read control.
- `CNVC_CFG1_*` and `CNVC_CUR1_*`: pixel-format conversion, CSC, degamma/realpha/dealpha, color keying, alpha LUT, and cursor control for DPP instance 1.
- `DSCL1_*`: scaler coefficient RAM access, tap control, scale ratios/init values, overscan, recout sizing, line-buffer memory config, and OBUF power/control.

Dependencies and integration role:
- This header depends only on the C preprocessor; it exports constants for use by AMD DRM display code that reads/writes hardware registers.
- The naming encodes both block instance (`CM0`, `CM1`, `DPP_TOP1`, `DSCL1`) and register field, so higher-level register programming code can combine masks/shifts with address definitions from companion headers.
- It is ABI/binary-tooling relevant because incorrect constants directly change on-wire MMIO programming of GPU display hardware.

Risks:
- Heavy repetition across instances and channels makes instance mixups easy, especially `CM0_*` vs `CM1_*` and `RAMA` vs `RAMB`.
- Bitfield widths vary subtly (`0x0003FFFFL`, `0x0007FFFFL`, `0x01FF0000L`, etc.); using the wrong mask or assuming uniform widths would corrupt register programming.
- The chunk begins mid-definition and ends truncated, so it should be treated as a partial view only.
- Because this is likely generated data, manual edits would be high risk unless regenerated from the authoritative register description source.

Study notes:
- Read this file as a hardware schema, not handwritten logic. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`.
- The color pipeline ordering visible here is notable: CNVC/pre-CSC/pre-degamma, CM/gamcor/blndgam/shaper/3DLUT, scaler (`DSCL1`), then DPP top/perfmon instrumentation.
- For reverse-engineering driver code, search for the register base names first (`CM_BLNDGAM_CONTROL`, `CM_3DLUT_MODE`, `DSCL1_SCL_MODE`, `CNVC_CFG1_FORMAT_CONTROL`) and then map writes back to these masks/shifts.
