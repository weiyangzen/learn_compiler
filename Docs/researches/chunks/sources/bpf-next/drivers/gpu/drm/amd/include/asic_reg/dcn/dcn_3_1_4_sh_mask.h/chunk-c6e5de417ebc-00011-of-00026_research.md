## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

This chunk is a partial view of an AMD DCN 3.1.4 ASIC register shift/mask header. It contains preprocessor `#define`s for bitfield shifts and masks used to compose or decode 32-bit display hardware registers. There is no executable logic, types, or inline helpers in the visible portion.

Important symbol groups visible:

- `CM1_*` and `CM2_*`: color-management register fields for DPP color blocks, including gamma correction (`GAMCOR`), blend gamma (`BLNDGAM`), shaper LUTs, 3D LUTs, HDR multiplier coefficients, coefficient formats, dealpha controls, memory power controls/status, and debug/test registers.
- `DC_PERFMON11_*`: performance monitor counter controls, state, interrupt/status bits, high/low counter value fields, and run/clock control fields.
- `DPP_TOP2_*`: DPP top-level clock gating, soft reset, CRC value/control, and host read control fields.
- `CNVC_CFG2_*`: converter configuration fields for surface pixel format, format control, fixed-point bias/scale, color keying, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR2_*`: cursor control, cursor color, and cursor floating-point scale/bias fields.
- `DSCL2_*`: display scaler coefficient RAM, scaler mode/taps, filter ratios/init values, overscan, blanking, recout/MPC size, line buffer, memory power, and output buffer controls.

The naming pattern is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the field mask. Many fields pack two values into one register, commonly low 16 bits and high 16 bits, for example CSC matrix pairs and color key low/high values. Region tables repeat for pairs such as `REGION_0_1` through `REGION_32_33`, with LUT offset masks like `0x000001FFL` / `0x01FF0000L` and segment-count masks like `0x00007000L` / `0x70000000L`.

Dependencies are implicit rather than textual: this header is meant to be included by AMDGPU/DC display driver code that performs MMIO register programming through generated register-access macros. The values are ABI/binary-tooling relevant because they encode hardware register layout; incorrect masks or shifts would cause wrong bit programming without compiler errors.

Integration role: this file bridges higher-level DCN display code and ASIC-specific register definitions. Code configuring color pipelines, cursors, scalers, memory power states, CRC, and perf counters can use these definitions to set fields without hardcoding bit positions locally.

Risks and caveats:

- The chunk begins and ends mid-file, so include guards, register address definitions, and surrounding generated context are not visible.
- These constants appear mechanically generated and highly repetitive; manual edits are risky because one wrong bit mask can silently corrupt hardware programming.
- Several fields use signed-looking full-width masks such as `0xFFFF0000L` and `0xFFFFFFFFL`; users should ensure downstream macros handle integer width/sign consistently.
- `*_CURRENT`, `*_UPDATE_PENDING`, status, ACK, and power-state fields likely have hardware sequencing requirements, but those semantics are not present in this header.

Study notes: treat this as a register-map reference, not logic. Useful review strategy is to group by hardware block prefix (`CM2`, `DSCL2`, `CNVC_CFG2`, etc.), then verify any consumer code uses the matching DPP instance number and the correct RAM bank (`RAMA` vs `RAMB`) or LUT selector before applying masks.
