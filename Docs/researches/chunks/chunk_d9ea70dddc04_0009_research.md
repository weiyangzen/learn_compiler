# Chunk Research: chunk_d9ea70dddc04_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 19875-22396

## Scope Summary

This chunk is a generated AMD DCN 2.0 register shift/mask header slice. It contains preprocessor constants only; there are no functions, structs, enums, branches, or executable statements. The exported surface is 2,117 `#define` macros: 1,054 `__SHIFT` constants and 1,063 `_MASK` constants.

The range starts in the middle of the `DSCL2_DSCL_MEM_PWR_CTRL` field definitions, then covers the tail of DPP instance 2 scaler/output-buffer masks, the full visible `CM2` color-management mask block, `DC_PERFMON15`, and DPP instance 3 top/CNVC/cursor/scaler masks. It then enters the `CM3` color-management block and ends in the middle of `CM3_CM_BLNDGAM_RAMA_REGION_32_33`.

## APIs and Entry Points

The API exposed by this chunk is a flat macro namespace for register-field programming:

- Shift macros use the form `<REGISTER>__<FIELD>__SHIFT` and provide the bit offset for a field inside a 32-bit register.
- Mask macros use the form `<REGISTER>__<FIELD>_MASK` and provide the field bitmask, normally with an `L` integer suffix.
- Register grouping is encoded by comment markers such as `// addressBlock: dce_dc_dpp2_dispdec_cm_dispdec`, `// addressBlock: dce_dc_dpp3_dispdec_dscl_dispdec`, and `// addressBlock: dce_dc_dpp3_dispdec_cm_dispdec`.

Major visible macro families:

- `DSCL2_DSCL_MEM_PWR_STATUS`, `DSCL2_OBUF_CONTROL`, and `DSCL2_OBUF_MEM_PWR_CTRL` expose tail DPP2 scaler/output-buffer memory power and output-buffer fields.
- `CM2_*` exposes DPP2 color-management fields: CM bypass/update state, input CSC matrices, gamut remap matrices, bias fields, degamma LUT index/data/write masks, degamma RAM A/B region programming, blend-gamma LUT and RAM A/B region programming, HDR multiplier, memory-power controls/status, dealpha, coefficient format, shaper LUT/RAM A/B programming, 3D LUT mode/index/data/read-write control/output normalization/offsets, and test-debug fields.
- `DC_PERFMON15_*` exposes DPP2/DC performance monitor fields for counter controls, counter state, perfmon controls, current-value interrupt/status/ack fields, and high/low counter reads.
- `DPP_TOP3_*` exposes DPP3 top-level clock, reset, CRC, and host-read fields.
- `CNVC_CFG3_*` exposes DPP3 surface pixel format, format conversion, FP bias/scale, color-key, and alpha 2-bit LUT fields.
- `CNVC_CUR3_*` exposes DPP3 cursor0 control, color, and FP scale/bias fields.
- `DSCL3_*` exposes DPP3 scaler coefficient RAM, mode/tap controls, scale ratios, initial phases, overscan, blanking, recout/MPC geometry, line-buffer format/memory controls, DSCL memory power, and output-buffer controls.
- `CM3_*` begins the DPP3 color-management block and mirrors early `CM2` functionality through input CSC, gamut remap, bias, degamma LUT/RAM A/B, and the first part of blend-gamma RAM A programming.

## Control Flow

There is no runtime control flow inside this header. The effective flow is compile-time and table-driven:

1. DCN 2.0 display source includes `dcn/dcn_2_0_0_sh_mask.h`.
2. Register-table macros or register helper macros reference a register field's `__SHIFT` and `_MASK` symbols.
3. AMDGPU/DC helpers combine field masks, shifts, register offsets from companion offset headers, and runtime values to read, modify, or write MMIO registers.

The order of definitions still matters for human and generator validation: fields are grouped by hardware block and repeated per DPP instance. DPP2 color-management fields precede DPP2 perfmon fields; DPP3 top/CNVC/cursor/scaler fields precede DPP3 color-management fields.

## State and Data Structures

This chunk defines constants, not mutable software state. The hardware state described by the constants includes:

- Scaler and output-buffer state: coefficient RAM selection/data, scaler modes, tap counts, filter ratios and initial phases, overscan/blanking geometry, recout/MPC rectangles, line-buffer format, line-buffer memory groups, LUT/output-buffer memory power force/disable/mode/status, and output-buffer hold/bypass behavior.
- Color-management state: CM bypass/update pending, input CSC and gamut remap matrices for normal and B paths, channel bias, degamma/blend-gamma/shaper LUT indices and data registers, LUT write masks, piecewise RAM A/B start/end/slope/region descriptors, HDR multiplier, dealpha, coefficient format, memory-power controls/status, 3D LUT data path, output normalization/offsets, and test-debug index/data.
- Performance-monitor state: counter event selection, counted-value selection, increment/run modes, hardware start/stop controls, counter state selectors, perfmon report count/control, interrupt enable/status/ack bits, and high/low counter read selectors.
- DPP3 top/converter/cursor state: DPP clock gating and soft reset, CRC controls/values, host-read control, pixel format conversion/crossbar/clamp/alpha behavior, floating-point bias/scale, color-key channels, cursor enable/mode/format/address-mode fields, and cursor color/scale/bias fields.

The macro prefixes encode hardware instance ownership. `CM2`, `DSCL2`, and `DC_PERFMON15` relate to the DPP2 pipeline area visible in this chunk; `DPP_TOP3`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, and `CM3` relate to DPP3.

## Dependencies

This chunk depends on the outer file context of `dcn_2_0_0_sh_mask.h`, including its include guard and generated naming convention. It is not useful alone without companion register offset definitions and the DC register access helpers that know how to apply masks and shifts.

Visible local include users of the full header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v10_0.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn20/irq_service_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_factory_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.c`

Practical consumers also depend on adjacent generated DCN 2.0 headers, especially register offset headers and any local register-list macros that bind `mm...` register names to these field masks and shifts. Same-named fields recur in other DCN version mask headers, so code must include the version-specific header matching the ASIC register layout.

## Risks and Edge Cases

- This is generated hardware metadata. A single incorrect shift or mask can silently program the wrong bits in a display register.
- The chunk starts and ends mid-register-family, so validating only this range can produce false "missing field" conclusions.
- Similar instance blocks are not interchangeable. `CM2` and `CM3` fields often mirror each other, but they target different DPP instances through companion offset/register tables.
- Some masks cover packed paired fields, such as matrix coefficient pairs or region descriptors with LUT offset and segment count in one register. Callers must use both the matching mask and shift.
- Field names with repeated terms are intentional generated names, for example `PERFCOUNTER_OFF_MASK_MASK`; renaming for readability would break macro consumers.
- Register layouts can differ across DCN generations even when symbolic field names are the same. Cross-version search results are useful for comparison but cannot prove compatibility.
- Because macros are untyped integer constants, misuse can compile cleanly: applying a `CM3` mask to a `CM2` register or a DCN 2.0 mask to a different generation may not fail at compile time.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of `DSCL2_DSCL_MEM_PWR_CTRL`, including earlier shift fields for LUT and line-buffer groups G1-G4. This chunk begins at `LB_G5_MEM_PWR_FORCE__SHIFT` and then includes the masks for the full register.
- The previous chunk also contains earlier DPP2 DSCL fields before the memory-power tail; complete DPP2 scaler coverage requires chunk `chunk_ebecb5de9d2f_0008`.
- The next chunk continues immediately after line 22396 with the rest of `CM3_CM_BLNDGAM_RAMA_REGION_32_33` and subsequent `CM3` blend-gamma RAM B, shaper, memory-power, 3D LUT, and debug fields.
- Register offsets for these fields are outside this chunk and must be resolved in companion `dcn_2_0_0_offset.h` data.
- Higher-level behavior, legal field values, sequencing requirements, and lock/update protocols are not encoded here; they must be resolved from DCN 2.0 display code and hardware programming documentation.
