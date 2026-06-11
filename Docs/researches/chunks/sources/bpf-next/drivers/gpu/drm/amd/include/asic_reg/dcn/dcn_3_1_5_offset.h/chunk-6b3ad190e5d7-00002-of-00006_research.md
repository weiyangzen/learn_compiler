## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`

Partial generated-style C header defining DCN 3.1.5 AMD display register offset macros. This chunk contains only preprocessor constants, no functions, types, includes, control flow, or tests.

Purpose: maps symbolic register names to numeric MMIO/register-index offsets for AMD DRM display hardware blocks. Each visible register has a paired `*_BASE_IDX` macro, consistently set to `2`, indicating the register base/index selector used by consumers.

Important symbols/configuration:
- `regHUBPREQ1_*`, `regHUBPREQ2_*`, `regHUBPREQ3_*`: HUBP request-side surface, VM, prefetch, flip, blanking, TTU/QoS, cursor, memory power, and timing parameter registers.
- `regHUBP2_*`, `regHUBP3_*`: HUBP surface config, viewport, request size, clock, VMPG, debug, and measurement-window registers.
- `regHUBPRET1_*` through `regHUBPRET3_*`: return/read-line control, interrupt, status, and memory power registers.
- `regCURSOR0_1_*` through `regCURSOR0_3_*`: cursor surface address, size, position, hot spot, stereo, DMDATA, and cursor memory power registers.
- `regDC_PERFMON8_*` through `regDC_PERFMON12_*`: display performance monitor counter/control/value registers.
- `regCNVC_CFG0/1/2_*`, `regCNVC_CUR0/1/2_*`: DPP converter pixel format, color keying, pre-CSC, degamma/alpha, cursor color/control registers.
- `regDSCL0/1/2_*`: scaler coefficient RAM, scale ratios/init, overscan, RECOUT/MPC sizes, line buffer, OBUF, and memory power registers.
- `regCM0/1/2_*`: color management CSC/gamut remap matrices, gamma correction LUTs, blend gamma LUTs, shaper LUTs, 3D LUT controls, HDR multiplier, and memory power registers.
- `regDPP_TOP0/1_*`: DPP control, soft reset, CRC, and host read control registers.

Dependencies: no source-level dependencies are visible in this chunk beyond the C preprocessor. The macros are intended for other driver code to include and use with register read/write helpers or register table initializers.

Integration role: this file is hardware-interface data, not behavior. It binds driver symbolic register access to the DCN 3.1.5 register map. The repeated instance pattern shows parallel display pipeline blocks: HUBP/HUBPREQ/HUBPRET/CURSOR instances `1-3`, DPP/CM/DSCL/CNVC instances `0-2` in this chunk.

Risks:
- Incorrect numeric offsets or `_BASE_IDX` values would direct MMIO accesses to the wrong register and can cause display corruption, hangs, bad power sequencing, or broken performance counters.
- The file is highly repetitive and likely generated; manual edits are risky because instance blocks differ mostly by prefix and offset ranges.
- This chunk starts and ends mid-file, so guard macros, includes, preceding instance definitions, and trailing `regCM2_*` definitions are not visible.
- Register names encode hardware semantics, but bit fields are not present here; safe use requires matching mask/shift definitions from other headers.

Study notes:
- Treat these as register address constants, not APIs.
- Follow the naming pattern: `reg<block><instance>_<REGISTER>` plus `reg<block><instance>_<REGISTER>_BASE_IDX`.
- Address block comments give useful grouping context, e.g. `dce_dc_dpp1_dispdec_cm_dispdec` with base address `0x5ac`, but the macro values themselves are the constants consumed by code.
- For behavior, search consumers of representative macros such as `regHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS`, `regCM1_CM_3DLUT_DATA`, or `regDSCL0_SCL_MODE`.
