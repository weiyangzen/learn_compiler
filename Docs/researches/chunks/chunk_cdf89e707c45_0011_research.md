# Chunk Research: chunk_cdf89e707c45_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 24851-27365

## Scope

This chunk is a generated-style slice of the DCN 3.0.0 register shift/mask header. It defines preprocessor constants for bit positions and masks in AMD display pipeline registers. There are no functions, types, storage objects, inline helpers, conditionals, or executable statements in this range.

The range contains 2,112 `#define` lines. It starts with the final four mask macros for `CM4_CM_BLNDGAM_RAMA_REGION_32_33`, then completes large portions of the DPP4 color-management block, the DPP4 performance-monitor block, and the beginning/middle of DPP5 DPP top, converter, cursor, scaler, output-buffer, and color-management blocks. The chunk ends at the comment for `CM5_CM_SHAPER_RAMA_END_CNTL_R`; that register's field macros are outside the requested range.

## APIs And Data Defined

The exported API is a set of global C preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a register field.
- `<REGISTER>__<FIELD>_MASK`: already-shifted bit mask for that field.

Major visible register families:

- `CM4_CM_BLNDGAM_*`: completion of DPP4 blend-gamma RAM A region masks and the full RAM B programming surface. RAM B includes per-channel start, start-segment, start-slope, start-base, end-base, end, end-slope, offset, and 34 piecewise-linear region descriptors. Region descriptor registers pack two regions per register, with 9-bit LUT offsets at bits 0 and 16 and 3-bit segment counts at bits 12 and 28.
- `CM4_CM_HDR_MULT_COEF`, `CM4_CM_MEM_PWR_CTRL`, `CM4_CM_MEM_PWR_STATUS`, `CM4_CM_DEALPHA`, `CM4_CM_COEF_FORMAT`, and `CM4_CM_SHAPER_*`: DPP4 color-management scalar controls, memory power controls/status, dealpha enable/alpha-blend mode, coefficient format selectors, shaper LUT mode/current state, shaper offsets/scales, shaper LUT index/data/write selection, and complete shaper RAM A/RAM B region descriptors.
- `CM4_CM_MEM_PWR_CTRL2`, `CM4_CM_MEM_PWR_STATUS2`, and `CM4_CM_3DLUT_*`: DPP4 shaper and HDR 3D LUT memory power controls/status, 3D LUT mode/size/current mode, 11-bit LUT index, 16-bit-pair data register, 30-bit data register, RAM select/write/read controls, output normalization, per-channel output offset/scale, and CM test-debug index/data.
- `DC_PERFMON16_*`: DPP4 display performance monitor register fields for counter event selection, counted-value selection, increment mode, hardware run/stop controls, counter state readout for counters 0-7, perfmon state/report count, count-off interrupt control/status/ack, run-enable start/stop selectors, counter interrupt status/ack bits, high/low counter values, and read selection.
- `DPP_TOP5_*`: DPP5 top-level DPP clock-enable and clock-gating fields, soft reset controls for CNVC/DSCL/CM/OBUF, CRC value and CRC control fields, and host-read rate control.
- `CNVC_CFG5_*` and `CNVC_CUR5_*`: DPP5 converter surface pixel format, alpha-plane enable, format expansion/conversion/bypass/clamp/crossbar fields, floating-point bias/scale fields, color keyer controls and ranges, 2-bit alpha LUT entries, pre-dealpha/pre-realpha controls, pre-CSC mode and matrix coefficients for active and B coefficient banks, coefficient format, pre-degamma mode/select, and cursor-0 control/color/FP scale-bias fields.
- `DSCL5_*`: DPP5 scaler coefficient RAM tap selection/data, scaler mode and coefficient-bank selectors, tap counts, 2-tap sharpness controls, manual replication factors, horizontal/vertical luma and chroma scale ratios/init phases, black color, update pending, autocal mode/pipe fields, extended overscan, OTG blanking, recout and MPC sizes, line-buffer format/configuration/counters, DSCL/LB memory power controls/status, OBUF control, and OBUF memory power fields.
- `CM5_CM_*`: DPP5 color-management control, post-CSC and gamut-remap modes/current modes, active and B-bank matrix coefficients, bias fields, gamma-correction and blend-gamma controls/LUT accessors, full gamma-correction RAM A/RAM B region programming, blend-gamma RAM A/RAM B region programming, HDR multiplier, memory power control/status, dealpha, coefficient format, shaper scalar/LUT controls, and the start of shaper RAM A endpoint programming.

Common field-width patterns in this chunk include 16-bit matrix/coordinate pairs packed at bits 0 and 16, 18- or 19-bit color/PWL values masked by `0x0003FFFFL` or `0x0007FFFFL`, 24-bit LUT data masked by `0x00FFFFFFL`, full 32-bit debug/low-value fields masked by `0xFFFFFFFFL`, and repeated two-bit memory-power state/force fields.

## Control Flow

There is no runtime control flow. This header slice is declarative register metadata only.

The only ordering is the generated hardware-block order:

1. Finish an already-open DPP4 blend-gamma RAM A region register.
2. Define DPP4 blend-gamma RAM B, HDR/dealpha/shaper, shaper RAM A/B, memory-power, 3D LUT, and debug masks.
3. Define DPP4 `DC_PERFMON16` masks.
4. Begin DPP5 blocks in address-block order: DPP top, CNVC config, CNVC cursor, DSCL, and CM.
5. Stop at the first comment for the next DPP5 shaper RAM A register.

Runtime sequencing is supplied by AMD display code that includes this header, selects a DPP instance, and writes hardware through register-access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write memory-mapped I/O, allocate memory, mutate driver state, take locks, or emit code.

The constants indirectly affect hardware state when consumers use them to compose register values. The affected hardware surfaces include color-management LUTs and piecewise-linear region tables, gamma-correction and blend-gamma selection, shaper and 3D LUT programming, DPP memory power gating, DPP performance counters and interrupts, DPP5 clock/reset/CRC controls, format conversion and cursor handling, scaler coefficients/geometry/line-buffer state, output-buffer state, and post-CSC/gamut-remap matrices.

## Dependencies

Visible and inferred dependencies:

- The matching DCN 3.0.0 offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`, supplies register addresses for the register names whose fields are defined here.
- AMDGPU DC display code includes these macros through DCN 3.0 register headers and uses the local `REG_SET`, `REG_UPDATE`, `REG_GET`, and related register helper patterns to combine offsets with field masks/shifts.
- DPP instance tables and register structs outside this header map logical blocks such as DPP4/DPP5, CNVC, DSCL, CM, and PERFMON to the corresponding macro names.
- The chunk depends on generated ASIC register metadata. The source itself does not document semantic enumerations for each mode value, write-one-to-clear behavior, reset values, or reserved-bit requirements.
- Consumers must keep these field definitions synchronized with hardware sequencing code for color management, cursor, scaler, memory power, CRC, and performance monitor programming.

## Risks And Invariants

- Boundary risk: lines 24851-24854 are only the mask half of `CM4_CM_BLNDGAM_RAMA_REGION_32_33`; the matching comment and `__SHIFT` macros for regions 32 and 33 are before this chunk.
- Boundary risk: line 27365 is only the comment for `CM5_CM_SHAPER_RAMA_END_CNTL_R`; all `CM5_CM_SHAPER_RAMA_END_CNTL_R__*` field macros are after this chunk.
- The header relies on exact name matching between offset macros and shift/mask macros. A correct mask paired with the wrong offset macro would still program the wrong hardware register.
- Many blocks are generated by copy-like repetition across color channels, RAM A/RAM B banks, region pairs, and DPP instances. Single-character mistakes in channel, bank, region number, or instance prefix can compile cleanly while targeting the wrong field.
- Region descriptor registers use packed fields with unused gaps: LUT offset masks use bits 0-8 and 16-24, while segment-count masks use bits 12-14 and 28-30. Consumers must not assume dense packing.
- Several controls expose current-state/readback fields next to requested-mode fields, such as post-CSC, gamut-remap, gamma-correction, blend-gamma, shaper, scaler coefficient RAM select, and update-pending bits. Driver code must treat status/current fields differently from writable request fields.
- Memory power fields use small multi-bit force/state encodings and separate disable bits. Incorrect masks can leave LUT, line-buffer, OBUF, shaper, gamma, blend-gamma, or HDR 3D LUT memories powered unexpectedly or inaccessible.
- Performance monitor fields include interrupt status and ack bits. Misusing status/ack masks can lose counter interrupts or leave interrupt status asserted.
- Full-width masks such as `0xFFFFFFFFL` and high-half masks such as `0xFFFF0000L` require callers to use the intended helper widths and value masking; unmasked values can overwrite adjacent packed fields.
- Macro namespace is global after inclusion. Mixing incompatible ASIC-family generated headers in one translation unit risks duplicate macro definitions or silently wrong field layouts.

## Unresolved Cross-Chunk References

- The start of `CM4_CM_BLNDGAM_RAMA_REGION_32_33`, including its comment and `__SHIFT` macros, is before line 24851.
- Earlier DPP4 color-management registers, including most of blend-gamma RAM A and preceding CM4 CM controls, are outside this chunk.
- The field definitions for `CM5_CM_SHAPER_RAMA_END_CNTL_R` and the remaining DPP5 shaper RAM A/B region descriptors continue after line 27365.
- Later DPP5 CM registers, later DPP instances, later address blocks, the file-level include guard, and the final `#endif` are outside this range.
- The numeric meaning of mode/select fields, legal programming order for LUT and RAM writes, polling requirements for update-pending/current fields, and reset/default values are not encoded in this macro slice and must be resolved from consumer code or hardware documentation.
