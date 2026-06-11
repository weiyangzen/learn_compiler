## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 register bitfield header. It defines `#define` constants for hardware register field shifts and masks, mainly for DPP color management, cursor/color conversion, scaler, performance monitor, and memory power controls. There is no executable logic here; consumers use these macros to compose, extract, and update MMIO register values.

Important symbol groups visible:

- `CM1_*`: DPP1 color-management fields for blend gamma RAM A/B, shaper LUT/RAM A/B, 3D LUT, HDR multiplier, coefficient format, dealpha, and CM memory power state/control.
- `DPP_TOP1_*`: DPP1 top-level clock gating, soft reset, CRC values/control, and host read throttling.
- `DC_PERFMON12_*`: performance counter control/state/value/interrupt fields for perfmon instance 12.
- `CNVC_CFG2_*` and `CNVC_CUR2_*`: DPP2 conversion/configuration and cursor color/control fields, including pixel format, alpha handling, pre-CSC matrices, pre-degamma, color keying, and cursor color/FP scale-bias.
- `DSCL2_*`: DPP2 scaler fields for coefficient RAM access, scaler mode/taps, filter ratios/init phases, overscan/blanking/recout/MPC sizing, line-buffer memory config, OBUF, and memory power controls.
- `CM2_*`: DPP2 color-management fields for post-CSC, gamut remap, bias, gamma correction, blend gamma, RAM A/B programming, LUT controls, and region definitions.

The dominant pattern is paired `__SHIFT` and `_MASK` constants. Register fields commonly pack two values into a 32-bit register, for example low 16 bits plus high 16 bits, or repeated region pairs with LUT offset at bits `0`/`16` and segment count at bits `12`/`28`. Region tables repeat for regions `0_1` through `32_33`, suggesting hardware PWL/gamma segments are programmed through compact paired region descriptors.

Dependencies are implicit: this header depends on AMDGPU/DCN register access code elsewhere to pair these masks with register addresses and helper macros. The `L` suffix on masks makes them long integer constants, so callers must still ensure correct unsigned width and avoid signed-shift surprises when composing 32-bit register values.

Integration role: this file is ABI-adjacent hardware-description source for the AMD display driver. It is likely included by generated register headers or DCN implementation code that writes DPP/CNVC/DSCL/CM registers. Correctness is critical because a wrong mask or shift can program color pipelines, scaler state, clock gating, power gating, CRC, or perf counters incorrectly.

Risks and study notes:

- The chunk starts and ends mid-file, so include guards, address definitions, earlier `CM1` fields, and later `CM2` fields are not visible.
- Repetition is intentional but error-prone; copied region macros should be checked mechanically against hardware XML/spec sources rather than hand-edited.
- Masks encode field widths: many color values are 16, 18, 19, 24, or 30 bits; callers must clamp values before shifting.
- Power-control fields such as `*_MEM_PWR_FORCE`, `*_MEM_PWR_DIS`, and `*_MEM_PWR_STATE` should be treated carefully because incorrect sequencing can affect hardware availability.
- `*_CURRENT`, `*_UPDATE_PENDING`, and RAM select/read-write fields imply double-buffered or latched hardware state; writes likely need synchronization through display update mechanisms outside this header.
