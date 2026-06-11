## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register field mask/shift header. It defines C preprocessor constants for bit positions and masks used to program display pipeline hardware registers. The visible area covers DPP instance 1 and starts DPP instance 2, with repeated register-field definitions for CNVC, cursor color management, scaler, color management, DPP top control, and related power/status blocks.

Important symbol families visible:

- `CNVC_CFG1_*` / `CNVC_CFG2_*`: converter configuration fields for surface pixel format, alpha plane enable, format expansion/conversion, bypass, color keying, alpha LUTs, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, and pre-realpha.
- `CM_CUR1_*` / `CM_CUR2_*`: cursor enable/mode, cursor colors, floating-point scale/bias, and cursor matrix coefficients for A/B matrix banks.
- `DSCL1_*` / `DSCL2_*`: display scaler coefficient RAM selection/data, scaler modes, taps, scale ratios, filter init values, overscan, recout/MPC sizing, line buffer configuration, memory power control/status, output buffer control, EASF sharpening/ring-estimation controls, ISHARP controls, LUT indexes/data, and piecewise-linear segment definitions.
- `CM1_*` / `CM2_*`: color-management control, post-CSC matrices and B-bank matrices, bias values, gamma correction LUT access/control, RAMA/RAMB region programming, HDR multiplier, memory power state, dealpha, and coefficient format.
- `DPP_TOP1_*`: DPP clock enable/gating controls, soft reset bits for CNVC/DSCL/CM/OBUF, DPP CRC values/control, and host read rate control.

The dependency model is macro-only: consumers include this header and use constants like `*_SHIFT` and `*_MASK` with register access helpers elsewhere in the AMD DRM display driver. The file itself declares no functions, types, includes, or runtime logic in this chunk. Its effective ABI is the exact numeric mapping between symbolic field names and hardware bit layouts.

Integration role: this header is part of low-level ASIC register metadata. Higher-level display code can write packed register values without hardcoding bit positions. The duplicated `1` and `2` blocks show per-pipeline/per-instance register namespaces with identical field layouts, allowing shared programming logic to target different DPP instances by selecting the correct register symbol family.

Risks and gotchas:

- The chunk begins mid-token with `efine`, so this is not a complete syntactic view of the file.
- These constants are hardware-contract data; a wrong mask or shift silently programs the wrong register bits.
- Many fields use full-width or high-bit masks such as `0xFFFFFFFFL`, `0xFFFF0000L`, and `0x80000000L`; signedness and integer width matter in consumers.
- Repeated RAMA/RAMB and PWL segment definitions are easy to confuse because names differ only by instance, channel, bank, or segment number.
- Some final segment registers omit slope fields, visible for `*_PWL_SEG5` or `*_PWL_SEG7`, which likely reflects hardware layout and should not be “completed” mechanically.

Study notes: read these macros as a hardware register schema, not hand-written logic. The pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`, with comments marking address blocks and register names. For compiler or tooling research, this file is useful as a large macro-heavy C header stressing preprocessing, tokenization, integer literal handling, and symbol-table scale rather than control-flow analysis.
