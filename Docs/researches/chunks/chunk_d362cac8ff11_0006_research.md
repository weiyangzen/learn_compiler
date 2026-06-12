# Chunk Research: chunk_d362cac8ff11_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 12477-15007

## Scope

This chunk is a generated DCN 1.0 shift/mask header range. It contains preprocessor constants only: `__SHIFT` values and `_MASK` values for hardware register fields. There are no functions, structs, enums, local variables, or executable statements.

The range starts at the tail of the `CURSOR3_CURSOR_CONTROL` field masks, then covers the rest of cursor 3 surface/size/position fields, HUBP/DPP perfmon field definitions, all DPP0 top/CNVC/DSCL/CM field definitions, and DPP1 top/CNVC/DSCL plus the first part of DPP1 CM through `CM1_CM_DGAM_RAMB_SLOPE_CNTL_B`.

Approximate macro families visible in this slice:

- `CURSOR3`: cursor 3 surface address, size, position, hotspot, stereo, destination offset, and cursor memory power fields.
- `DC_PERFMON11` and `DC_PERFMON12`: perf counter control, state, interrupt/status, high/low counter-value fields.
- `DPP_TOP0` and `DPP_TOP1`: DPP clock/reset, CRC, and host-read fields for DPP instances 0 and 1.
- `CNVC_CFG0/1` and `CNVC_CUR0/1`: pixel format conversion, denorm/color-key/cursor conversion fields.
- `DSCL0/1`: scaler coefficient RAM, mode, taps, ratios, init values, overscan, line-buffer, output-buffer, and DSCL memory power fields.
- `CM0`: complete DPP0 color-management field set in this chunk, including matrices, IGAM/DGAM/RGAM LUT programming, gamut remap, clamp/denorm/output controls, memory power, and debug.
- `CM1`: matching DPP1 color-management field set begins here and continues past the line-range boundary.

## APIs And Register Field Surface

This file's public API is the macro naming contract consumed by AMD display register tables. A field such as `DSCL0_SCL_MODE__DSCL_MODE__SHIFT` and `DSCL0_SCL_MODE__DSCL_MODE_MASK` gives downstream code the bit position and bitmask used by field access helpers. The companion address header supplies the `mm...` register address, while this `_sh_mask.h` file supplies per-field packing/unpacking metadata.

The DPP field table pattern is visible in downstream headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp.h`, where macros like `TF_SF(DSCL0_SCL_MODE, DSCL_MODE, mask_sh)` expect exactly these generated names. That makes the macro spelling and instance numbering part of the ABI between generated register headers and display pipeline code.

Important register groups in this chunk:

- Cursor 3 fields: low/high surface address fields split into 32-bit and 16-bit portions; height/width fields; X/Y position and hotspot fields; stereo enable and primary/secondary offsets; destination X offset; cursor memory power force/disable/light-sleep mode and state.
- Perfmon 11/12 fields: event select, counter value select, increment mode, hardware control, run-enable mode, count-off gating, restart, interrupt enable/status/ack, active state, counter select, counter state lanes 0-7, global perfmon state, clock enable, and high/low counter readback.
- DPP top fields: DPP clock enable, several DPP/DISPCLK gate-disable controls, test clock selection, soft reset/reset status, CRC channel values, CRC enable/continuous-selection/window configuration, and host read selection.
- CNVC fields: surface pixel format, format expansion/conversion, alpha enable, bypass and update-pending status, floating-point scale/bias, denormal mode, color-keyer enable/selection, and per-channel color-key values.
- CNVC cursor fields: cursor enable/mode, expansion mode, alpha enable, valid/write flags, and cursor color/FP scale-bias fields.
- DSCL fields: coefficient RAM tap select/data, scaler operating mode and coefficient RAM bank selection, tap counts, 2-tap sharpening controls, manual replication, horizontal/vertical scale ratios and initial phases for luma/chroma/bottom fields, black offsets, update/autocal controls, overscan, OTG blanking, recout/MPC geometry, line-buffer data format/memory controls, DSCL memory power control/status, and output-buffer controls.
- CM0/CM1 color fields: color output matrices A/B, input CSC, gamut-remap, output CSC, bias/scale values, IGAM indexed LUT and PWL access, DGAM/RGAM LUT index/data/write enables, RAM A/B start/slope/end/region definitions, HDR multiplier, range clamp, denorm, CM output controls, random seeds, memory power, and test debug index/data. CM1 is incomplete in this chunk because the range stops during `CM1_CM_DGAM_RAMB_*`.

## Control Flow

There is no runtime control flow in this header range. All logic is deferred to code that includes these macros and passes them into register access wrappers or generated field-table initializers.

Downstream control flow typically selects a DPP instance, scaler path, cursor path, color pipeline stage, or perfmon counter; uses a register address macro from a companion `_d.h` header; then uses the matching `__SHIFT`/`_MASK` macros from this file to compose or extract bitfields. Hardware sequencing, such as programming scaler coefficients, updating color LUT RAMs, polling memory-power state, reading perfmon counters, or enabling CRC capture, is not expressed in this chunk.

The only visible preprocessor organization is comment-delimited address blocks and register names. The include guard and surrounding preprocessor structure are outside the requested line range.

## State And Data Effects

The chunk directly stores no state and mutates nothing at compile time beyond defining macros. Its constants describe hardware state that other code can read or write:

- Cursor state: framebuffer address, dimensions, screen position, stereo offsets, cursor memory power state, and latency perfmon selection.
- Perfmon state: selected events, counting modes, active/idle state bits, interrupt status/ack bits, and counter value readback.
- DPP top state: clock gates, soft reset, CRC capture configuration/readback, and host read routing.
- CNVC state: pixel format conversion, alpha handling, denormalization, keying, cursor conversion, and cursor color values.
- DSCL state: scaler coefficient RAM contents, mode/bank selection, tap/ratio/init programming, recout/MPC geometry, line-buffer/output-buffer modes, and DSCL memory power state.
- CM state: color matrices, degamma/regamma LUT programming, transfer-function region tables, gamut remap/output CSC, clamp/denorm controls, CM output format/mode controls, memory power, and debug data.

Because these are untyped integer macros, invalid field combinations are not rejected here. Correctness depends on downstream code using the right field for the right register and respecting DCN 1.0 hardware programming order.

## Dependencies

- Companion register-address definitions are required for actual MMIO access. This `_sh_mask.h` file only provides shifts and masks.
- The AMD display code depends on the generated naming convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Macros such as `TF_SF`/`IPP_SF` construct field tables by token pasting against these names.
- Instance suffixes are significant. `DPP_TOP0`, `CNVC_CFG0`, `DSCL0`, and `CM0` define instance 0 fields; `DPP_TOP1`, `CNVC_CFG1`, `DSCL1`, and `CM1` mirror the same pipeline for instance 1. Callers rely on address tables to pair these fields with the matching instance.
- The visible address block comments identify generated hardware blocks: `dce_dc_dcbubp3...dc_perfmon`, `dce_dc_dpp0...`, and `dce_dc_dpp1...`. Those block names tie the macro surface to DCN display hardware, not to Linux software modules.
- Field semantics beyond names, bit positions, and masks depend on AMD hardware documentation or the register database that generated this file. This chunk alone does not define enumerated meanings for mode values.

## Risks And Invariants

- The chunk begins mid-register: the first visible lines are the final masks for `CURSOR3_CURSOR_CONTROL`; the corresponding shifts and earlier masks are before line 12477. A merged report should avoid treating cursor control as fully covered here.
- The chunk ends mid-register family. It includes `CM1_CM_DGAM_RAMB_SLOPE_CNTL_B` but stops before the rest of CM1 DGAM RAMB slope/end/region fields and later CM1 RGAM/output/debug fields.
- Shift/mask pairs must stay consistent. A bad shift with a correct mask, or vice versa, compiles cleanly but causes incorrect MMIO bitfield writes.
- Instance 0 and instance 1 families should remain structurally parallel where hardware supports it. Divergence between `DSCL0` and `DSCL1`, or between `CM0` and `CM1`, may be real hardware variation but should be treated cautiously unless confirmed by generated source data.
- LUT and coefficient RAM fields are sequencing-sensitive downstream. Index/data/write-enable fields for IGAM, DGAM, RGAM, and DSCL coefficient RAM can corrupt color/scaler state if call sites use the right masks in the wrong order.
- Memory power fields have force/disable/state bits. Incorrect use can leave DSCL, cursor, or CM RAM unavailable when later programming expects it to be powered.
- Perfmon interrupt status and acknowledge fields share registers with readback/counter metadata. Misusing masks can either fail to clear interrupts or clear the wrong status bit.
- `0xFFFFFFFFL` masks and high-bit masks use `L` suffixes. On host build environments where `long` width differs, macro arithmetic should still be handled through the kernel's established register helpers; ad hoc signed arithmetic would be risky.
- The file is generated; manual edits are high risk because downstream token-pasting macros offer little type safety and may fail only at compile time or, worse, at hardware runtime.

## Unresolved Cross-Chunk References

- Lines before 12477 define the start of `CURSOR3_CURSOR_CONTROL`, including its shift constants and earlier field masks.
- The address macros for all registers in this chunk are in companion generated address headers, outside this requested slice.
- The include guard, file banner, generation metadata, and earlier DCN register families are outside this range.
- DPP0/DPP1 register-address tables and field-table users such as `dcn10_dpp.h`, `dcn10_ipp.h`, and related source files determine which subset of these fields is actually programmed in each display path.
- Enumerated values for fields such as `DSCL_MODE`, pixel formats, LUT modes, CSC modes, coefficient RAM selection, and memory power states are not defined in this chunk.
- The continuation of CM1 after `CM1_CM_DGAM_RAMB_SLOPE_CNTL_B` is in a later chunk and is needed to describe the full DPP1 color-management field surface.
