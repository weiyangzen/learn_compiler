## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.2.0 register bitfield header. It defines `#define` constants for register field shifts and masks used by DRM/AMD display code to pack, unpack, and update MMIO register values. The visible portion covers DPP/display pipe instances `1` and `2`, plus `DC_PERFMON10` and `DC_PERFMON11`.

Important symbol groups:

- `DC_PERFMON10_*` and `DC_PERFMON11_*`: performance counter control, state, interrupt/status/ack, counter value low/high, and perfmon run/clock controls. These define fields such as `PERFCOUNTER_EVENT_SEL`, `PERFCOUNTER_INC_MODE`, `PERFCOUNTER_INT_EN`, `PERFMON_CLK_ENABLE`, and per-counter interrupt bits.
- `DPP_TOP1_*` / `DPP_TOP2_*`: display pipe processor top-level controls, including clock enables/gating disables, soft resets for `CNVC`, `DSCL`, `CM`, `OBUF`, `HIST`, CRC values/control, and host read rate control.
- `CNVC_CFG1_*` / `CNVC_CFG2_*`: converter configuration for surface pixel format, alpha plane enable, format expansion/conversion, channel crossbar, FP bias/scale, color/luma keying, alpha LUTs, pre-dealpha/pre-realpha, pre-CSC matrix coefficients, coefficient format, and pre-degamma.
- `CM_CUR1_*` / `CM_CUR2_*`: cursor color-management fields, including cursor enable/mode/update-pending, cursor colors, FP scale/bias, and two banks of cursor matrix coefficients.
- `DSCL1_*` / `DSCL2_*`: scaler, line buffer, output buffer, EASF/sharpening, overscan, recout/MPC sizing, filter ratios/init values, coefficient RAM programming, memory power controls/status, and ISHARP controls. The visible `DSCL2` block is truncated mid-definition at `DSCL2_DSCL_EASF_RINGEST_FORCE`.
- `CM1_*`: color-management block for pipe 1, including bypass/update state, post-CSC matrices, bias, gamma correction LUT programming, RAM A/B gamma-region descriptors, HDR multiplier, memory power, dealpha, histogram configuration/data/status/interrupt, and debug index/data.

Dependencies are implicit C preprocessor consumers elsewhere in the AMDGPU DC driver. This header provides constants only; it has no functions, types, includes, or executable logic in the visible chunk. Integration likely depends on paired register-address headers and helper macros that combine `__SHIFT` and `_MASK` definitions for read-modify-write operations.

Risks and gotchas:

- These constants are hardware ABI: wrong masks/shifts can corrupt display pipe programming or cause hangs, bad color output, broken scaling, missed interrupts, or invalid power-state transitions.
- Many blocks are repeated per pipe with only numeric prefixes changed. Copy/paste or generator errors are hard to spot manually.
- Several fields use full-width masks like `0xFFFFFFFFL`; callers must use unsigned-width-safe operations to avoid sign/width surprises.
- Some fields represent status/ack pairs; writing ack bits incorrectly could clear interrupts unintentionally.
- This chunk starts and ends mid-file, so include guards, address definitions, generation source, and neighboring pipe blocks are not visible.

Study notes: read this as a hardware field map, not business logic. The naming pattern is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For practical use, pair these masks with the corresponding register address definitions, then trace call sites that program DPP, CNVC, DSCL, CM, cursor, histogram, gamma, or DC perfmon state.
