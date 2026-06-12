# Chunk Research: chunk_c4dd23c24c89_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 22743-25263

## Scope

This chunk is a generated-style slice of the AMD DCN 4.2.0 shift/mask header. It contains preprocessor constants only: `__SHIFT` values and `_MASK` values for bitfields in display hardware registers. There are no functions, structs, enums, variables, conditionals, or executable statements in the requested range.

The range contains 2,116 `#define` lines and 9 visible `addressBlock` comments. It starts in the middle of the `HUBPREQ3_DCSURF_PRIMARY_META_SURFACE_ADDRESS` register group and ends inside the `DC_PERFMON10_PERFCOUNTER_STATE` group.

The visible address blocks cover the tail of the HUBP request path for instance 3, HUBP return path for instance 3, cursor instance 3, HUBP performance monitor instance 9, DPP top/config/color/scaler blocks for DPP0, the CM0 color-management block, and the beginning of DPP performance monitor instance 10.

## APIs And Data Defined

The exported API is the macro namespace consumed by AMD display register-table code:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a field inside a register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for that field.

Major groups in this chunk:

- `HUBPREQ3_*`: surface metadata addresses, DCC/TMZ surface control, flip control and flip interrupts, in-use and earliest-in-use addresses, TTU/QoS controls, VM/aperture/TLB fields, blanking/destination/prefetch/vblank/flip/nominal timing parameters, per-line delivery, cursor request settings, memory power controls/status, UCLK p-state forcing, and HUBPREQ status registers.
- `HUBPRET3_*`: HUBP return control, memory power controls/status, read-line controls and read-line values/status, and interrupt mask/type/clear/status fields.
- `CURSOR0_3_*`: cursor control, address, size, position, hot spot, stereo, destination offset, cursor memory power state, DMDATA address/control/QoS/status/software access, and HUBP 3DLUT control/address/DLG parameter fields.
- `DC_PERFMON9_*`: performance-counter control, counted-value selection, counter state, perfmon state/report count, run-enable start/stop selection, counter interrupt status fields, and perfmon counter value registers.
- `DPP_TOP0_*`: DPP control/clock/reset/disable/status fields, soft reset, CRC values and CRC control, and host-read control.
- `CNVC_CFG0_*`: pixel format, format control, fixed-point conversion bias/scale, color keyer controls and channel values, alpha LUTs, pre-dealpha, pre-CSC mode and matrix coefficients for A/B paths, coefficient format, pre-degamma, and pre-realpha.
- `CM_CUR0_*`: cursor color-management controls, cursor color entries, floating-point scale/bias, matrix mode, and A/B cursor matrix coefficients.
- `DSCL0_*`: scaler coefficient RAM selection/data, scaler modes and taps, DSCL control/update/autocal, filter ratios/init values for luma/chroma, black color, overscan, OTG blanking, recout/MPC sizes, line-buffer format/control/status, scaler memory power controls/status, output-buffer control/power, EASF modes, SC matrix, EASF ring estimator and bilateral-filter tuning, iSharp mode and LUT controls, noise thresholds/gains, and sharpening PWL segments.
- `CM0_*`: post-CSC control and coefficients for A/B paths, bias, gamma-correction control/LUT access, RAM A/B gamma-region setup for RGB channels, HDR multiplier, memory power controls/status, dealpha, coefficient format, test debug access, histogram controls/scales/coefficients/biases/lock/index/data/status, and histogram interrupt control.
- `DC_PERFMON10_*`: beginning of DPP performance monitor 10, including counter control, counter control 2, and the first four shift macros for `PERFCOUNTER_STATE`.

These macros are field metadata, not register offsets. The matching register addresses live in `dcn_4_2_0_offset.h`; consumers combine offsets with the shift/mask constants here through AMD display register helper tables.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish the open `dce_dc_dcbubp3_dispdec_hubpreq_dispdec` field definitions.
2. Define `HUBPRET3`, `CURSOR0_3`, and `DC_PERFMON9` field metadata.
3. Define DPP0 top, conversion config, cursor color-management, scaler, and color-management field metadata.
4. Start `DC_PERFMON10` field metadata.

Runtime sequencing is in consumers that program these registers, for example plane setup, flips, scaler programming, cursor updates, color pipeline programming, memory power management, histogram collection, and performance monitoring.

## State And Data Effects

This header chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate driver structures, or acquire locks.

The constants do affect hardware behavior indirectly when used by DCN 4.2 display code. Incorrect masks or shifts would cause consumers to write the wrong bits within otherwise-correct registers. Affected hardware state includes:

- Surface address metadata, DCC enablement, TMZ fields, flip state, flip interrupts, and in-use address readback for HUBPREQ3.
- Request/return buffering, read-line accounting, and HUBPRET3 interrupt handling.
- Cursor plane positioning, format, stereo controls, DMDATA handling, and cursor-local 3DLUT programming.
- DPP0 format conversion, color keying, pre/post color-space conversion matrices, cursor color matrixing, gamma correction RAMs, histogram capture, and HDR multiplier.
- DSCL0 scaler mode, tap selection, filter coefficients, overscan/viewport dimensions, line-buffer behavior, EASF/iSharp sharpening controls, and scaler memory power state.
- DC performance monitor counter selection, gating, interrupt status, and sampled counter values.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h` supplies the corresponding `mm<REGISTER>` offsets and `_BASE_IDX` values for these field definitions.
- DCN 4.2 consumers include this header alongside the offset header, including `display/dmub/src/dmub_dcn42.c`, `display/dc/irq/dcn42/irq_service_dcn42.c`, `display/dc/gpio/dcn42/hw_factory_dcn42.c`, `display/dc/gpio/dcn42/hw_translate_dcn42.c`, `display/dc/resource/dcn42/dcn42_resource.c`, and `display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`.
- Register table macros such as `TF_SF(...)` in DPP headers consume field names like `CM0_CM_GAMCOR_CONTROL` and `DSCL0_SCL_MODE` to populate typed register/shift/mask structures.
- AMD display register helpers depend on the naming invariant that `REG__FIELD__SHIFT` and `REG__FIELD_MASK` pair with the same field and with the correct register offset macro.
- Hardware register database generation is an external dependency. This source slice does not prove the values match DCN 4.2.0 hardware documentation.

## Risks And Invariants

- Boundary risk: the chunk starts at line 22743, after the `//HUBPREQ3_DCSURF_PRIMARY_META_SURFACE_ADDRESS` comment on line 22742. Tools that require the heading inside the chunk may treat the first two macros as ungrouped unless they inspect the prior line.
- Boundary risk: the chunk ends at line 25263 inside `DC_PERFMON10_PERFCOUNTER_STATE`, so only `CNT0/SEL0` and `CNT1/SEL1` shift macros are visible here. The remaining shifts and all masks for that register are in the next chunk.
- Shift/mask pairing is the core invariant. Most complete fields in this range have both `__SHIFT` and `_MASK` definitions; incomplete boundary groups must be resolved across neighboring chunks.
- Many masks are full-width or high-bit masks such as address fields and interrupt/status fields. Signedness or truncation mistakes in consumers would be risky if constants are stored in too-small types.
- Several fields encode state or side effects, such as interrupt clear bits, flip pending/status bits, memory power force/disable bits, LUT index/data windows, debug index/data windows, and histogram lock/status fields. The header does not indicate read-only, write-one-to-clear, or latch semantics.
- Repeated blocks are highly regular and easy to misuse by instance number: `HUBPREQ3/HUBPRET3/CURSOR0_3` are instance-3 HUBP/cursor fields, while `DPP_TOP0/CNVC_CFG0/CM_CUR0/DSCL0/CM0` are DPP0 pipeline fields.
- Color, scaler, gamma, EASF, iSharp, and histogram fields are numerically dense. A wrong shift or mask can silently corrupt image quality rather than causing an obvious failure.
- Performance-monitor fields expose event selection, run gating, counter state, and interrupt status. Incorrect use could produce misleading diagnostics without affecting normal display output.
- The macro namespace is global after inclusion. Including incompatible ASIC-family shift/mask headers in the same translation unit could redefine identical register names with different field layouts.

## Unresolved Cross-Chunk References

- The register comment for `HUBPREQ3_DCSURF_PRIMARY_META_SURFACE_ADDRESS` is immediately before this chunk at line 22742.
- Earlier `HUBPREQ3` surface pitch, VMID, primary/secondary surface-address, and secondary high-C definitions are before this range and complete the same `dce_dc_dcbubp3_dispdec_hubpreq_dispdec` address block.
- The matching `dcn_4_2_0_offset.h` offset macros are outside this file and are required to map these field definitions to real MMIO addresses.
- The remainder of `DC_PERFMON10_PERFCOUNTER_STATE`, plus later `DC_PERFMON10` perfmon control/value fields, follows line 25263.
- Runtime semantics for write-one-to-clear bits, status polling, LUT programming order, memory power sequencing, and locking are not encoded here; they must be resolved in DCN 4.2 consumer code or hardware documentation.
