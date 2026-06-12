# Chunk Research: chunk_1c1c7fe9d7fd_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 19959-22467

## Scope

This chunk is a generated-style slice of the DCN 3.1.2 register shift/mask header. It defines bit-position and bit-mask macros for display pipeline registers. There are no functions, structs, enums, storage objects, includes, or executable statements in this range.

The range contains 2,118 `#define` lines. All visible definitions follow the generated field API shape:

- `<REGISTER>__<FIELD>__SHIFT`: bit shift for a named field inside a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

The chunk begins inside the `CM2_CM_SHAPER_RAMB_REGION_12_13` register, after its shift macros and with only mask macros visible, continues through the tail of DPP instance 2 color-management/perfmon fields, then covers most of DPP instance 3 converter, cursor, scaler, color-management, DPP top, and perfmon fields. It ends inside the `DC_PERFMON14_PERFMON_CNTL` register before the rest of the perfmon14 block.

## APIs And Data Defined

This header exports preprocessor constants consumed by AMD display register helper code. The macros do not perform reads or writes themselves; they describe field layout for registers whose addresses are supplied by the matching DCN 3.1.2 offset header.

Major register groups visible in this range:

- Partial `CM2` shaper and 3D LUT tail: `CM2_CM_SHAPER_RAMB_REGION_12_13` mask tail, `CM2_CM_SHAPER_RAMB_REGION_14_15` through `32_33`, `CM2_CM_MEM_PWR_CTRL2`, `CM2_CM_MEM_PWR_STATUS2`, `CM2_CM_3DLUT_*`, 3D LUT output normalization/offset/scale registers, and `CM2_CM_TEST_DEBUG_*`.
- `DPP_TOP2` top-level control and diagnostics: DPP clock/gate controls, soft reset fields for CNVC/DSCL/CM/OBUF, CRC value and CRC control fields, and host-read rate control.
- `DC_PERFMON13`: performance-counter control, counter-state selection for counters 0-7, perfmon state/rpt-count/control-off interrupt fields, current-value interrupt/ack/status fields, and low/high counter readout masks.
- `CNVC_CFG3`: DPP3 converter fields for surface pixel format, format expansion/conversion, alpha handling, bypass and clamp controls, floating-point bias/scale, color keyer thresholds, 2-bit alpha LUT, pre-dealpha, pre-CSC mode and coefficients, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR3`: cursor0 enable/type/mode, expansion, clamping, source selection, degamma, alpha, color, and floating-point scale/bias fields.
- `DSCL3`: scaler coefficient RAM selection/data, scaler mode and tap controls, DSCL control, 2-tap/alpha controls, manual replication, horizontal and vertical luma/chroma scale ratios and initial phases, black color, update/autocal controls, overscan, OTG blanking, recout/MPC size, line-buffer data format and memory control/status, DSCL memory power control/status, and output-buffer control/power fields.
- `CM3` color-management block: CM bypass/update, post-CSC controls and coefficients, gamut remap controls and coefficients, bias, gamma correction, blend gamma, HDR multiplier, memory power controls/status, dealpha and coefficient format controls, shaper control/LUT/configuration, 3D LUT mode/index/data/read-write/output normalization/output offset-scale fields, and test/debug fields.
- `DPP_TOP3`: instance-3 DPP clock/gate controls, soft reset, CRC readout/control, and host-read rate control.
- Partial `DC_PERFMON14`: performance-counter control, secondary counter control, counter state/select fields for counters 0-7, and the beginning of `PERFMON_CNTL`.

The `CM3` sections are highly regular. Gamma correction, blend gamma, and shaper registers each expose RAM A/RAM B start, end, offset, LUT index/data/control, and region mapping fields. The region registers generally pack two exponential regions per 32-bit register with low-region fields at shifts `0x0` and `0xc`, and high-region fields at shifts `0x10` and `0x1c`; the masks use the corresponding low/high bit ranges.

## Control Flow

There is no runtime control flow. The preprocessor also has no visible conditionals in this slice.

The only ordering is generated register-map order:

1. Finish the visible tail of DPP2 `CM2` shaper/3D-LUT/debug definitions.
2. Define DPP2 top-level and perfmon13 field layouts.
3. Define DPP3 converter, cursor, scaler, and color-management field layouts.
4. Define DPP3 top-level field layouts.
5. Start DPP3 perfmon14 field layouts.

Runtime sequencing, such as when to program LUTs, wait for update-pending bits, poll memory power status, acknowledge perf-counter interrupts, or reset subblocks, lives in driver code and hardware programming documentation rather than in this header.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, mutate driver state, access MMIO, take locks, or perform synchronization.

The constants indirectly affect hardware state when included by code that uses them with register access helpers. Incorrect values in this chunk could cause consumer code to set, clear, poll, or acknowledge the wrong bits for:

- DPP2/DPP3 clock gating, soft resets, CRC capture, and host-read pacing.
- CNVC3 pixel format conversion, alpha handling, pre-CSC/pre-degamma, color keying, cursor, and floating-point scale/bias behavior.
- DSCL3 filter coefficient selection/programming, luma/chroma scaling, line-buffer setup, overscan, output geometry, and DSCL/OBUF memory power.
- CM3 post-CSC, gamut remap, gamma correction, blend gamma, shaper LUT, 3D LUT, memory power, HDR multiplier, and debug/test controls.
- DC_PERFMON13 and DC_PERFMON14 counter event selection, run/stop behavior, current-value interrupts, counter state selection, and interrupt acknowledgement.

Several visible fields are status or handshake-like fields by name, such as `*_UPDATE_PENDING`, `*_CURRENT`, `*_MEM_PWR_STATE`, `PERFCOUNTER_ACTIVE`, `*_INT_STATUS`, and `*_INT_ACK`. This header does not identify access type, reset value, write-one-to-clear behavior, or required polling order.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` supplies the matching register address macros. This chunk supplies only bit layouts.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` include both `dcn_3_1_2_offset.h` and `dcn_3_1_2_sh_mask.h`.
- AMD display register helper macros depend on the generated naming convention to pair offsets with field masks/shifts in register tables and MMIO read/write helpers.
- The hardware register database or generator is an external dependency. Local source alone cannot prove that a mask/shift matches DCN 3.1.2 silicon behavior.
- Adjacent ASIC-family headers, such as other `dcn_*_sh_mask.h` files, expose similarly named registers. Consumers must include the DCN 3.1.2 header that matches the selected offset table and hardware generation.

## Risks And Invariants

- Boundary risk: line 19959 starts with mask definitions for `CM2_CM_SHAPER_RAMB_REGION_12_13`; the corresponding comment and shift macros for this register are before the requested range.
- Boundary risk: line 22467 ends after `DC_PERFMON14_PERFMON_CNTL__PERFMON_RPT_COUNT_MASK`; the remaining masks for `DC_PERFMON14_PERFMON_CNTL` and subsequent `DC_PERFMON14_PERFMON_CNTL2`, current-value interrupt, and counter readout registers are after this chunk.
- For every complete field visible in this chunk, shift and mask values must stay paired. A correct mask with an incorrect shift, or vice versa, will silently corrupt field programming through generated helpers.
- Many registers are repeated per DPP instance and differ only by instance number prefixes such as `CM2` versus `CM3`, `DPP_TOP2` versus `DPP_TOP3`, and `DC_PERFMON13` versus `DC_PERFMON14`. Copy/generation errors can be hard to spot because the bit layouts are intentionally similar.
- Region-pair registers pack two logical LUT regions into one 32-bit register. Consumers must not treat low-region and high-region masks as independent registers.
- LUT programming fields (`*_LUT_INDEX`, `*_LUT_DATA`, `*_LUT_CONTROL`, RAM A/B select, 30-bit enable, write-enable masks) likely have sequencing requirements not represented here. Wrong bit definitions can corrupt color pipelines rather than fail at compile time.
- Memory power force/disable/state fields must match the power-management code's expectations. Mismatched masks can leave DSCL, OBUF, shaper, or 3D-LUT memories in an unintended state.
- Perfmon status and ack masks must preserve write semantics. Treating a status bit like an ack bit, or using an ack mask on the wrong bit, can lose performance-counter interrupts or leave them asserted.
- Macro namespace is global after inclusion. Including incompatible ASIC-generation headers in one translation unit can produce redefinition hazards or bind register tables to the wrong field layout.

## Unresolved Cross-Chunk References

- The start of `CM2_CM_SHAPER_RAMB_REGION_12_13`, including its comment and all visible `__SHIFT` definitions, is before this chunk.
- Earlier DPP2 CM shaper setup, including `CM2_CM_SHAPER_RAMB_REGION_0_1` through `10_11` and the surrounding shaper control/LUT definitions, is before this chunk.
- The rest of `DC_PERFMON14_PERFMON_CNTL` follows this chunk, including masks for `PERFMON_CNTOFF_AND_OR`, `PERFMON_CNTOFF_INT_EN`, `PERFMON_CNTOFF_INT_STATUS`, and `PERFMON_CNTOFF_INT_ACK`.
- The remainder of the `DC_PERFMON14` block follows this chunk, including `PERFMON_CNTL2`, current-value interrupt/status/ack fields, and counter low/high value registers.
- File-level license text, include guard, previous DPP0-DPP2 register groups, later DPP3/perfmon continuation, and final `#endif` are outside this range.
- Access semantics, legal values, reset defaults, and programming order for these fields require consumer code and hardware documentation; this macro-only chunk exposes names and bit positions only.
