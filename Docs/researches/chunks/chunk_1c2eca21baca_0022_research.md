# Chunk Research: chunk_1c2eca21baca_0022

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 51819-54393

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header segment. It contains C preprocessor constants only: no functions, no structs, no inline helpers, and no executable control flow. The constants expose bit positions (`__SHIFT`) and bit masks (`_MASK`) for several hardware register blocks:

- the tail of MPC RMU1 shaper RAMB and 3D LUT definitions;
- a complete MPC RMU2 shaper/3D LUT mask block;
- DC performance monitor instances 25 and 26;
- HPO top clock gating;
- ABM backlight and histogram/luma statistic blocks for ABM0 through ABM4;
- HDA/Azalia controller, endpoint, and input-endpoint interface fields;
- legacy VGA sequencer and the beginning of VGA CRT controller indexed fields.

The chunk begins in the middle of the `MPC_RMU1_SHAPER_RAMB_REGION_*` family and ends in the middle of `CRT0A`, so both boundaries require adjacent chunks for complete register-family coverage.

## APIs and Constants

The exposed API surface is a flat set of generated register-field macros consumed by AMDGPU/DCN register access code. Each field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`: zero-based bit offset.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field.

Major macro groups in this range:

- `MPC_RMU1_*` tail definitions:
  - `MPC_RMU1_SHAPER_RAMB_REGION_32_33` completes the RMU1 RAMB exponential-region pair for regions 32 and 33.
  - `MPC_RMU1_3DLUT_MODE`, `INDEX`, `DATA`, `DATA_30BIT`, `READ_WRITE_CONTROL`, `OUT_NORM_FACTOR`, and per-channel output offset/scale registers define the RMU1 3D LUT programming interface.

- `MPC_RMU2_*` shaper and 3D LUT definitions:
  - Shaper control, per-channel offsets/scales, LUT index/data/write-enable selection.
  - RAMA and RAMB start/end controls for B/G/R channels.
  - RAMA and RAMB exponential region pairs `0_1` through `32_33`, with repeated `LUT_OFFSET` and `NUM_SEGMENTS` fields for each region pair.
  - 3D LUT mode, index/data access, 30-bit data path enable, RAM select/read select/write mask, output normalization, and per-channel output offset/scale.

- `DC_PERFMON25_*` and `DC_PERFMON26_*`:
  - `PERFCOUNTER_CNTL` selects event, counted value, increment mode, hardware control, run-enable mode, counter-off behavior, restart, interrupts, active state, and counter selector.
  - `PERFCOUNTER_CNTL2` selects counted-value type, hardware stop sources, counter-off selector, and control selector.
  - `PERFCOUNTER_STATE` packs state and select bits for counters 0 through 7.
  - `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW` cover monitor state, report count, counter-off interrupt behavior, clock/run gating, interrupt status/ack bits, and 48-bit-ish high/low counter readback pieces.

- HPO top:
  - `HPO_TOP_CLOCK_CONTROL__HPO_HDMISTREAMCLK_GATE_DIS` controls HDMI stream clock gating disable for the HPO top block.

- `ABM0_*` through `ABM4_*`:
  - `BL1_PWM_*` registers describe ambient, user, target/current ABM level, final/minimum duty cycle, automatic ABM/PWM control, sample-rate counters, and group-2 double-buffer/lock state.
  - `DC_ABM1_CNTL` and `IPCSC_COEFF_SEL` control ABM enable/bypass and input color-space coefficient selection.
  - `ACE_OFFSET_SLOPE_0..4`, `ACE_THRES_12`, `ACE_THRES_34`, and `ACE_CNTL_MISC` describe adaptive contrast enhancement slope/offset, thresholds, lock/update-pending/readback bits, and missed-frame status.
  - `HGLS_REG_READ_PROGRESS` and `HG_MISC_CTRL` describe histogram/luma-stat readback progress, missed-frame clear bits, bin configuration, frame-start update selection, update-pending, and lock bits.
  - `LS_*` registers expose luma sum, min/max, filtered min/max, pixel count, threshold, and min/max pixel-value counts.
  - `HG_SAMPLE_RATE`, `LS_SAMPLE_RATE`, histogram bin shift flags/indexes, `HG_RESULT_1..24`, and `BL_MASTER_LOCK` describe histogram sampling and result readback.

- HDA/Azalia controller and endpoints:
  - CORB and RIRB pointer, control, status, size, base-address, response-interrupt, immediate command, immediate response, DMA-position, and wall-clock counter fields.
  - `AZENDPOINT_IMMEDIATE_COMMAND_*` output/input data and index fields for endpoint indexed immediate-command interfaces.

- VGA indexed legacy registers:
  - Sequencer registers `SEQ00` through `SEQ04` define reset, clocking, map mask, character-map select, and memory mode fields.
  - CRT controller registers begin at `CRT00` and run through the first mask in `CRT0A`, covering horizontal/vertical totals, display end, blank/sync timing, overflow bits, row scan, byte pan, and cursor start/disable state.

## Control Flow

There is no runtime control flow in this chunk. The declaration order is the only structure:

1. Finish the tail of RMU1 shaper RAMB and define RMU1 3D LUT fields.
2. Define the full RMU2 shaper, shaper RAMA/RAMB region tables, and RMU2 3D LUT fields.
3. Define DC performance monitor instance 25 under the MPC display performance monitor address block.
4. Define HPO top clock control and DC performance monitor instance 26.
5. Repeat the same ABM register pattern for ABM0, ABM1, ABM2, ABM3, and ABM4.
6. Define HDA/Azalia controller and endpoint immediate-command register fields.
7. Define VGA sequencer fields and enter the VGA CRT controller field set.

Driver runtime behavior is indirect: other code includes this header and uses the macro pairs in register read, write, and read-modify-write helpers. Correct behavior depends on the mask and shift values matching the hardware register layout.

## State Model

The chunk describes hardware register state, not software-owned state.

- RMU shaper state covers LUT mode, LUT indices/data, region segmentation metadata, per-channel start/end bounds, scale/offset, and active/current mode readback bits. RAMA/RAMB definitions imply double-buffered LUT storage.
- RMU 3D LUT state covers mode/size/current mode, 11-bit indices, 16-bit or 30-bit data access, RAM selection, write masks, read selection, normalization, and per-channel output offset/scale.
- Perfmon state covers event selection, counting mode, hardware start/stop/counter-off controls, active state, interrupt status/ack bits, clock/run enable selection, and low/high counter readback.
- ABM state covers PWM duty/level controls, automatic update cadence, lock/update-pending/readback-double-buffer bits, ACE tuning, histogram/luma-stat sampling, missed-frame flags, and result registers.
- HDA/Azalia state covers command/response ring pointers and DMA addresses, interrupt controls/status, immediate command/response handshakes, DMA position buffer address, endpoint immediate-command index/data windows, and wall-clock counter readback.
- VGA state covers legacy sequencer and CRT timing bitfields that are usually programmed through indexed VGA I/O/MMIO paths.

None of these macros allocate, mutate, or synchronize state. They define the bit-level contract used by code elsewhere.

## Dependencies

Visible dependencies are naming and generated-header conventions rather than C symbol dependencies:

- Consumers need companion register address/offset definitions for the same register names, likely in the matching `dcn_3_0_2_offset.h` and related generated AMD DCN headers. This chunk provides only shifts and masks.
- Register access helpers elsewhere must combine these macros with the corresponding address macros and MMIO/indexed-register accessors.
- Address block comments identify logical owners: `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`, `dce_dc_hpo_hpo_top_dispdec`, `dce_dc_hpo_hpo_dcperfmon_dc_perfmon_dispdec`, `dce_dc_opp_abm<N>_dispdec`, `dce_dc_hda_azcontroller_azdec`, endpoint Azalia blocks, and VGA indexed blocks.
- ABM0 through ABM4 share the same logical field names after the instance prefix. Consumers are expected to select the correct instance-specific register name rather than iterate through an array defined here.
- HDA/Azalia CORB/RIRB and immediate command fields depend on hardware protocol semantics outside this header; this file does not state ordering, polling, or reset requirements.

The chunk has no includes, local helper macros, type references, function calls, or compile-time conditionals.

## Risks and Invariants

- Boundary incompleteness: line 51819 starts at `MPC_RMU1_SHAPER_RAMB_REGION_32_33`, while earlier RMU1 RAMB region pairs are outside this chunk. Line 54393 ends after `CRT0A__CURSOR_START_MASK`; `CRT0A__CURSOR_DISABLE_MASK` and later CRT fields are outside this chunk.
- Generated names with hardware fields that already contain `MASK` produce names such as `PERFCOUNTER_OFF_MASK_MASK`. This is expected for this style of header but can be confused with a duplicate macro error during manual review.
- Repeated generated blocks invite copy-generation drift. RMU2 RAMA/RAMB region pairs use a fixed bit layout: low region offset at bits 0..8, low region segment count at bits 12..14, high region offset at bits 16..24, and high region segment count at bits 28..30. A single wrong suffix or region number would break only that pair.
- ABM0 through ABM4 are structurally identical in this chunk. Any consumer assuming one ABM instance can substitute for another must still use the correct register prefix and address block.
- Several status/ack fields share registers. Callers must preserve unrelated bits during writes and follow hardware-specific clear/ack semantics that are not encoded by these masks.
- Lock and update-pending fields appear throughout ABM/ACE/HGLS/PWM registers. Register programming code must respect double-buffer and frame-start update sequencing; this header only exposes bits, not sequencing rules.
- Full-register masks (`0xFFFFFFFFL`) and high-bit masks (`0x80000000L`, `0xE0000000L`) use an `L` suffix. That is normal for Linux generated register headers, but consumers should treat values as register-width masks rather than signed arithmetic values.
- HDA ring base-address fields have unimplemented low bits and alignment masks. Code that writes these fields must maintain required alignment; the masks alone do not validate DMA address suitability.
- VGA indexed fields are byte-sized masks mixed into the same generated header style as 32-bit DCN fields. Consumers must use the correct indexed VGA access path and register width.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the complete RMU1 shaper RAMB region sequence and for the address block context before `MPC_RMU1_SHAPER_RAMB_REGION_32_33`.
- The following chunk is needed to complete `CRT0A` and the rest of the VGA CRT controller register field definitions.
- Companion offset/address definitions are outside this source chunk. This report cannot map these fields to concrete MMIO offsets by itself.
- Driver-side users of the RMU, perfmon, ABM, HDA/Azalia, and VGA fields are outside this generated header segment. Cross-referencing AMD DCN display, audio, and backlight code is required to classify each field as read-only, write-only, sticky status, write-one-to-clear, or firmware-controlled.
