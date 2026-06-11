## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

Partial chunk of a generated-style AMD DCN 3.5.1 ASIC register bitfield header. It contains `#define` constants for register field shifts and masks, with names following `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. These are used by low-level AMD DRM display code to pack, unpack, test, and update memory-mapped hardware registers without hard-coded bit arithmetic at call sites.

Important visible register groups:

- `CURSOR0_3_DMDATA_*`: cursor dynamic metadata QoS, status, software control, and software data fields. Notable status bits include `DMDATA_DONE`, `DMDATA_UNDERFLOW`, and `DMDATA_UNDERFLOW_CLEAR`.
- `DC_PERFMON9_*`, `DC_PERFMON10_*`, `DC_PERFMON11_*`: display performance monitor counter controls, state, interrupt/status, high/low counter values, and run/stop configuration. These expose repeated perf counter layouts for multiple perfmon instances.
- `DPP_TOP0_*` and `DPP_TOP1_*`: Display Pipe Processor top-level controls, clock gating, soft reset, CRC readback/control, and host read rate control.
- `CNVC_CFG0_*` and `CNVC_CFG1_*`: converter configuration for surface pixel format, alpha plane enable, format conversion, color keying, pre-dealpha/realpha, pre-CSC matrices, coefficient formats, and pre-degamma.
- `CNVC_CUR0_*` and `CNVC_CUR1_*`: cursor controls, cursor color registers, and cursor floating-point scale/bias fields.
- `DSCL0_*` and `DSCL1_*`: display scaler controls including coefficient RAM tap select/data, scaler mode, tap count, scale ratios, filter init values, overscan, blanking, recout/MPC sizes, line-buffer format/memory partitioning, memory power control/status, and output buffer controls.
- `CM0_*` and `CM1_*`: color management controls including post-CSC matrices, gamut remap matrices, bias, gamma correction LUT controls, RAM A/B piecewise region programming, HDR multiplier coefficient, memory power, dealpha, and coefficient format fields.

Dependencies are purely preprocessor-level. This chunk declares constants only; it has no functions, types, includes, or direct logic visible here. Its consumers are expected to combine each `*_MASK` with the corresponding `*_SHIFT` when constructing register values. The `L` suffix on masks makes them long integer constants, matching the conventional style in AMD register headers.

Integration role: this file is ABI/binary-tooling relevant because these constants describe hardware register layouts. Display driver code using these masks writes exact bit positions into GPU MMIO registers. The repeated `0`/`1` instance naming indicates the same hardware block layout is replicated per display pipe or monitor instance, letting higher-level code select the correct register family for a pipe.

Risks and cautions:

- Any incorrect mask or shift can silently corrupt adjacent hardware fields.
- Repeated blocks such as `CM0`/`CM1`, `DSCL0`/`DSCL1`, and `DC_PERFMON9`/`10`/`11` are easy to edit inconsistently.
- Several fields use full-width masks like `0xFFFFFFFFL`; callers must avoid shifting or sign-sensitive operations on inappropriate integer types.
- The chunk begins and ends mid-file, so header guards, includes, register address definitions, and the complete `DC_PERFMON11` block are not visible.
- Many fields are status/ack/control bits; write-one-to-clear or latch semantics cannot be determined from this header alone.

Study notes: treat this as a generated hardware contract rather than hand-authored logic. The useful way to read it is by subsystem prefix: perf counters, DPP top, converter, cursor, scaler, and color management. For each register, pair `FIELD__SHIFT` with `FIELD_MASK`; do not assume field meanings beyond the symbolic names without the corresponding hardware documentation or driver usage sites.
