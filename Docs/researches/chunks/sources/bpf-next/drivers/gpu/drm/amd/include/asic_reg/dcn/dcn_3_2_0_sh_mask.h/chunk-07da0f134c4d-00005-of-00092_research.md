## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 register field shift/mask header. It defines C preprocessor constants for bitfield extraction and programming of display hardware registers, with each register field represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Purpose: provide ABI-sensitive hardware register metadata for AMDGPU DRM display code. These macros are used by lower-level register access helpers to pack, update, and decode MMIO register fields without hardcoding bit positions at call sites.

Important visible register groups:

- `HUBPREQ3_*`: hub request timing, prefetch, vblank/flip/nominal parameters, per-line delivery, cursor request timing, memory power control/status, UCLK p-state forcing, and status registers.
- `HUBPRET3_*`: hub pre-transform control, memory power state, read-line interrupt/status/value configuration.
- `CURSOR0_3_*`: cursor plane control, GPU surface address high/low, size/position/hotspot, stereo offset, destination offset, cursor memory power, and `DMDATA` metadata transfer controls/status.
- `CNVC_CFG0_*` and `CNVC_CFG1_*`: converter/input format configuration for DPP pipes 0 and 1, including surface pixel format, alpha enable, format conversion, color keying, pre-dealpha/pre-realpha, pre-CSC matrices, coefficient format, and pre-degamma.
- `CNVC_CUR0_*` and `CNVC_CUR1_*`: cursor color/format controls within the converter path.
- `DSCL0_*` and `DSCL1_*`: scaler coefficient RAM selection/data, scaler mode/taps, scale ratios, filter init values, overscan, OTG blanking, recout/MPC size, line buffer configuration, memory power, and output buffer controls.
- `CM0_*` and `CM1_*`: color management controls including post-CSC, gamut remap, bias, gamma correction LUTs, region tables for RAM A/RAM B, HDR multiplier, memory power, dealpha, coefficient format, and debug access.
- `DPP_TOP0_*`: DPP clock gating, soft reset, CRC values/control, and host read rate control.

Dependencies are implicit: this header depends on consumers knowing the corresponding register addresses from another generated register-address header. The macros here only describe fields, not register offsets or access functions. The `L` suffix on masks makes them long integer constants, matching common AMD register macro conventions.

Integration role: this file is part of the DCN display hardware interface layer. It is likely included by AMD display resource/register tables and used by macros that perform read-modify-write operations, field packing, diagnostics, and debug dumps. Because these constants mirror silicon register layouts, they are effectively part of the driver’s hardware ABI contract.

Risks:

- A wrong shift or mask can silently corrupt unrelated hardware fields during MMIO writes.
- Repeated pipe-indexed blocks such as `CNVC_CFG0`/`CNVC_CFG1`, `DSCL0`/`DSCL1`, and `CM0`/`CM1` are easy to mechanically desynchronize.
- Several fields span high bits, for example masks using `0x80000000L`; signedness assumptions in consumers could matter if values are not handled as unsigned register words.
- The chunk starts mid-token (`CH_SETTINGS_C`) and ends mid-definition (`CM1_CM_GAMCOR_RAMB_REGION_26_27...NUM_SEGMEN`), so this is not a complete compilable view of the header.

Study notes: read these macros as a register map rather than executable logic. The naming convention encodes hardware block, instance, register, field, and whether the constant is a shift or mask. For understanding driver behavior, pair this file with the corresponding register address header and the AMD DCN code that calls field update helpers for hubp, dpp, dscl, cnvc, cursor, and color management programming.
