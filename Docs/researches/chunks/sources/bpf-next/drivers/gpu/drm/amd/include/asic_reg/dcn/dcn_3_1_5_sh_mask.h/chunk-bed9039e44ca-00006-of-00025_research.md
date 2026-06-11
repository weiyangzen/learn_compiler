## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a hardware register bitfield mask/shift header for AMD DCN 3.1.5 display blocks. It contains only preprocessor constants, mapping register fields to `__SHIFT` and `_MASK` values for use by low-level DRM/AMD display code when packing, unpacking, or updating memory-mapped registers.

Important visible register groups:

- `CM0_*` and `CM1_*`: color-management pipeline registers for two DPP/CM instances. Visible fields cover gamma correction (`GAMCOR`), blend gamma (`BLNDGAM`), shaper LUTs, 3D LUTs, HDR multiplier, dealpha, coefficient formats, gamut remap, post-CSC matrices, bias registers, memory power control/status, and debug data.
- `*_RAMA_*` / `*_RAMB_*`: double-buffered LUT RAM programming regions. These repeatedly define start/end/base/slope/offset and region descriptors for RGB channels and regions `0_1` through `32_33`.
- LUT access controls: `*_LUT_INDEX`, `*_LUT_DATA`, `*_LUT_CONTROL`, `CM_3DLUT_*`, and shaper LUT write masks expose indexed register programming paths.
- `DPP_TOP0_*`: DPP top-level clock gating, soft reset, CRC value/control, and host read-rate fields.
- `DC_PERFMON11_*`: display performance monitor counter control, state, interrupt/status, high/low counter value, and run/stop selection fields.
- `CNVC_CFG1_*`: converter configuration for DPP1, including surface pixel format, alpha enable, format crossbar, floating-point bias/scale, color keying, pre-dealpha, pre-CSC matrix coefficients, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR1_*`: cursor control/color/FP scale-bias register fields.
- `DSCL1_*`: scaler coefficient RAM, scaling mode/taps, filter ratios/init values, overscan, recout/MPC sizing, line-buffer format/memory partitioning, memory power, and output buffer controls.

Dependencies are implicit C preprocessor consumers: this file supplies numeric constants but defines no functions, types, includes, or runtime logic in the visible chunk. The constants are intended to be combined with register read/modify/write helpers elsewhere, typically by shifting field values by `__SHIFT` and masking with `_MASK`.

Integration role is ABI/hardware-interface critical. These names encode the contract between driver source and DCN 3.1.5 register layout. Incorrect masks or shifts would cause writes to the wrong hardware bits, affecting display color processing, scaling, cursor composition, CRC/debug reads, perf counters, memory power management, or soft reset/clock gating.

Risks and gotchas:

- The file is highly repetitive and likely generated; manual edits are error-prone.
- Many fields pack multiple logical values into one 32-bit register, often RGB/channel pairs or region pairs. Callers must mask before shifting and avoid disturbing neighboring fields.
- Several control/status pairs include “current”, “pending”, “state”, “ack”, and “status” fields; write semantics may differ even though this header only exposes bit positions.
- RAMA/RAMB double-buffering and LUT host/config/read selectors imply sequencing requirements outside this chunk.
- The chunk begins and ends mid-file, so header guards, includes, earlier/later address blocks, and complete symbol coverage are not visible.

Study notes: treat this as a register dictionary, not executable logic. The main pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. For comprehension, group by block prefix (`CM`, `CNVC`, `DSCL`, `DPP_TOP`, `DC_PERFMON`) and then by function: color pipeline, converter/cursor, scaler, top control, and perf/debug.
