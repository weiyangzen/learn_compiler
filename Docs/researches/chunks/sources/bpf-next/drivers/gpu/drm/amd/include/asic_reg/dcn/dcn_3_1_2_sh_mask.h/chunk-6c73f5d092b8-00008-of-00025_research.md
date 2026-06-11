## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

Partial view of a generated-style register bitfield header for AMD DCN 3.1.2 display hardware. This chunk contains only `#define` macros of the form `REG__FIELD__SHIFT` and `REG__FIELD_MASK`; there is no executable logic. Its purpose is to provide the exact bit positions/masks driver code uses when packing and unpacking MMIO register values.

Visible register families and roles:
- `CM1_*` and `CM2_*`: color-management blocks for DPP instances, including post-CSC, gamut remap, bias, gamma/blend gamma, shaper LUTs, HDR/3D LUTs, dealpha/realpha, coefficient format selection, and memory power control/status.
- `DPP_TOP1_*`: top-level DPP control, soft reset, CRC capture, host read throttling.
- `DC_PERFMON12_*`: display performance-monitor counters, event selection, interrupt/status, and counter state control.
- `CNVC_CFG2_*` and `CNVC_CUR2_*`: input format conversion and cursor configuration for another DPP pipe; includes pixel format, expansion/crossbar/clamp control, pre-CSC/degamma, color keying, alpha LUT, and cursor mode/colors.
- `DSCL2_*`: scaler programming for another pipe, including coefficient RAM programming, tap counts, scale ratios/init phases, overscan, recout/MPC sizing, line-buffer partitioning, and memory power state.

Important symbols/configuration patterns:
- Most programming surfaces expose both control bits and “current”/“update pending” state bits, e.g. `*_MODE_CURRENT`, `*_UPDATE_PENDING`; callers likely need to respect hardware latching semantics.
- LUT-backed units are heavily parameterized: `*_LUT_INDEX`, `*_LUT_DATA`, `*_WRITE_EN_MASK`, `*_RAMA_*`, `*_RAMB_*`, region tables `REGION_0_1` through `REGION_32_33`. This suggests piecewise-linear or segmented transfer-function hardware with two RAM banks for double-buffering or bank selection.
- Power management is explicit across CM/DSCL/OBUF blocks via `*_MEM_PWR_CTRL` and `*_MEM_PWR_STATUS`, so register programming may depend on bringing SRAMs out of low-power state first.
- `CNVC_CFG2_FORMAT_CONTROL` exposes bypass, MSB alignment, clamp, and channel crossbar selection, which are easy to misprogram because multiple orthogonal transforms are packed into one register.
- `DSCL2_SCL_*` macros show fixed-point scaler ratios/init values (`27-bit` ratio fields, `24-bit` frac + `4-bit` int style init fields), relevant to precision and phase behavior.

Dependencies and integration role:
- This header depends conceptually on matching register-address headers for DCN 3.1.2; by itself it only defines bit layouts, not register offsets.
- Driver C code in AMD display/DC layers will include these macros when constructing register writes, often via helper macros like `REG_SET`/`REG_UPDATE` or equivalent MMIO packing helpers.
- The names encode hardware instance identity (`CM1`, `CM2`, `DPP_TOP1`, `DSCL2`, `CNVC_CFG2`), so the header is part of the software-to-hardware ABI for specific display pipeline instances.

Risks:
- Very high copy/paste density: the file is mechanically repetitive, so wrong-instance use (`CM1_*` vs `CM2_*`, `DSCL2_*` vs other pipe blocks) is a realistic maintenance bug.
- Macros are untyped numeric constants (`...L`), so misuse in shifts/masks is compile-time legal and may only fail as wrong hardware programming.
- LUT/region tables are especially error-prone: offsets, segment counts, RAMA/RAMB bank selection, and write-enable masks must stay consistent with the programming sequence in calling code.
- Partial chunk shows mixed instance namespaces in one file; readers should confirm whether adjacent offset headers or register maps align the same instance numbering before tracing call sites.

Study notes:
- Treat this file as a hardware schema, not logic. The key is grouping by block and programming flow rather than reading linearly.
- For reverse-engineering call paths, start from higher-level blocks: `CNVC` input conversion, `DSCL` scaling, `CM` color pipeline, `DPP_TOP` control/CRC, then map each to the corresponding driver stage.
- When tracing LUT programming, follow the sequence: mode/control register, index/data register, write-enable/bank select, then region/start/end tables.
