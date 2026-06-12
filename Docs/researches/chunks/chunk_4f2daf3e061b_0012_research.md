# Chunk Research: chunk_4f2daf3e061b_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 27396-29975

## Scope

This chunk is a generated-style AMD DCN 2.0 register bitfield header segment. It contains C preprocessor constants only: `*_SHIFT` values for field offsets and `*_MASK` values for packed hardware fields. There are no functions, structs, enums, executable statements, includes, or header guards in this line range.

The range starts in the middle of the `MPCC_OGAM6_MPCC_OGAM_RAMB_REGION_20_21` register definition, then covers complete blocks for `MPCC_OGAM7`, MPC output CSC/perfmon, ABM0, and OPP pipe instances 0-4. It ends inside `FMT5_FMT_CONTROL`, with the remaining FMT5 control shifts and masks after the chunk.

## APIs And Register Surface

The API surface is the set of preprocessor symbols included by DCN20 display code and consumed through register helper macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `SF`, `SRI`, and `OPP_SF`. Each field has the convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major register groups in this chunk:

- Tail of `MPCC_OGAM6_MPCC_OGAM_RAMB_REGION_20_21`, plus `MPCC_OGAM6_MPCC_OGAM_RAMB_REGION_22_23` through `32_33`.
- Full `dce_dc_mpc_mpcc_ogam7_dispdec` block: `MPCC_OGAM7_MPCC_OGAM_MODE`, LUT index/data/RAM control, RAMA and RAMB start/slope/end controls for B/G/R channels, and RAMA/RAMB region-pair registers `0_1` through `32_33`.
- `dce_dc_mpc_mpc_ocsc_dispdec`: output color-space conversion format, per-output `MPC_OUT0` through `MPC_OUT5` CSC mode and matrix coefficient registers for A and B banks, plus OCSC test/debug index and data.
- `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON17_*` counter control, counter-state, perfmon control, compare/value, high, and low registers.
- `dce_dc_opp_abm0_dispdec`: backlight PWM levels, ABM controls, ACE offsets/slopes/thresholds, histogram/luma statistics, histogram sample rates, bin shift controls, histogram results 1-24, and master lock.
- OPP instance groups for pipes 0-4: `FMTn`, `DPGn`, `OPPBUFn`, `OPP_PIPEn`, and `OPP_PIPE_CRCn` register masks.
- Start of `dce_dc_opp_fmt5_dispdec`: FMT5 clamp component, dynamic expansion control, and first four `FMT5_FMT_CONTROL` shift fields.

## Control Flow

There is no local software control flow. Runtime behavior is indirect: DCN20 display code pairs these masks/shifts with register offsets from companion `dcn_2_0_0_offset.h` and writes memory-mapped hardware registers.

The visible hardware programming flows implied by these fields are:

- MPCC OGAM programming selects LUT RAM A or B, enables write color masks, programs RAM index/data, writes per-channel piecewise-linear region descriptors, polls/reads config status, and finally selects an output gamma mode.
- MPC OCSC programming selects output CSC mode and loads 3x4 color matrices into A or B coefficient banks for outputs 0-5.
- Perfmon programming selects counters, controls counter state, enables/masks interrupts, and reads captured high/low counter values.
- ABM programming controls backlight PWM levels, adaptive brightness mode, ACE thresholds/curves, luma statistics, histogram bins, and register locking.
- FMT/DPG/OPPBUF/OPP_PIPE/CRC programming controls output formatting, truncation/dithering, clamping, 4:2:0/4:2:2 behavior, display pattern generation, output-buffer segmentation/3D parameters, pipe clock/bypass state, and CRC capture/result reads.

Concrete consumers visible outside this chunk include `dcn20_mpc.c`, where OGAM masks drive output gamma LUT setup and mode selection, and `dcn20_opp.h`, where DPG, OPPBUF, and FMT mask/shift lists populate OPP register-field tables.

## State

This header does not allocate C state. It names hardware state packed into registers:

- MPCC OGAM mutable state: gamma mode, LUT index/data, RAM A/B selection, write enables, config status, start/end/slope/base values, and per-region LUT offsets/segment counts.
- MPC output CSC state: coefficient format, mode, A/B matrix banks, and test/debug index/data.
- DC perfmon state: selected counters, clear/freeze/enable controls, compare values, overflow/underflow status, interrupt/mask bits, and captured counter values.
- ABM/PWM state: ambient/user/target/current/final/minimum duty levels, ABM enable and mode controls, ACE curve tables, histogram/luma counters, sample-rate controls, and master lock state.
- OPP pipe state: formatter clamp/dither/encoding controls, DPG colors and dimensions, OPP buffer segmentation and dummy data, pipe clock/bypass flags, and CRC control/results.

Several fields are status or pending indicators rather than plain write fields, for example `MPCC_OGAM_CONFIG_STATUS`, `DPG_DOUBLE_BUFFER_PENDING`, `OPPBUF_DOUBLE_BUFFER_PENDING`, `OPP_PIPE_CLOCK_ON`, `OPP_PIPE_CRC_ONE_SHOT_PENDING`, and perfmon overflow/underflow flags.

## Dependencies

Direct dependencies are the C preprocessor and the AMD register-definition naming convention. Practical dependencies include:

- Companion register address macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`.
- DC register accessor macros and table-building macros that concatenate register and field names with `__SHIFT` or `_MASK`.
- DCN20 MPC code, especially `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn20/dcn20_mpc.c` and `dcn20_mpc.h`, for MPCC OGAM and MPC OCSC masks.
- DCN20 OPP code, especially `sources/linux/drivers/gpu/drm/amd/display/dc/opp/dcn20/dcn20_opp.h`, for DPG, OPPBUF, and formatter masks.
- ABM code under `sources/linux/drivers/gpu/drm/amd/display/dc/dce/`, which programs `DC_ABM1_*` registers that are defined in this chunk.
- Hardware documentation or register database for DCN 2.0 display blocks; this file appears generated and does not document field access policy beyond bit positions and masks.

## Risks

- Incorrect shifts or masks can silently program the wrong hardware bits. High-impact areas include MPCC OGAM RAM selection/configuration, LUT region descriptors, OCSC matrix coefficients, ABM PWM/ACE controls, formatter dithering/encoding fields, pipe clock/bypass fields, and CRC controls.
- The chunk boundaries split logical registers. Line 27396 is only the final mask for `MPCC_OGAM6_MPCC_OGAM_RAMB_REGION_20_21`, and line 29975 stops before the rest of `FMT5_FMT_CONTROL`.
- Many register groups are mechanically repeated across instances. Hand edits can introduce instance skew between MPCC OGAM6/7, OPP pipes 0-4, or CSC outputs 0-5.
- Some fields encode latched status, pending bits, interrupt controls, clear/reset semantics, or hardware locks. The header does not say which fields are read-only, write-one-to-clear, double-buffered, or timing-sensitive.
- OGAM region descriptors are dense paired fields: low region offset/segment at bits 0 and 12, high region offset/segment at bits 16 and 28. A wrong field pairing can corrupt gamma curve layout rather than failing at compile time.
- The constants use `L`-suffixed hexadecimal masks. Consumers assume these masks fit the expected register width and are interpreted consistently by the register helper types.

## Unresolved Cross-Chunk References

- The beginning of the `MPCC_OGAM6` block, including earlier RAMB regions and likely RAMA/mode/LUT fields, is before line 27396.
- `MPCC_OGAM6_MPCC_OGAM_RAMB_REGION_20_21` starts before this chunk; only its final `REGION21_NUM_SEGMENTS_MASK` is visible here.
- The remainder of `FMT5_FMT_CONTROL`, including shifts after `FMT_SPATIAL_DITHER_FRAME_COUNTER_BIT_SWAP` and all masks for the register, is after line 29975.
- Later FMT5 registers, and likely DPG5/OPPBUF5/OPP_PIPE5/CRC5 definitions if present, are outside this chunk.
- The companion offset definitions are not in this chunk, so register addresses and base indices cannot be verified here.
- Consumer initialization tables that instantiate these symbols for DCN20 resources are outside this chunk; this slice cannot prove which of the many visible instance fields are actually referenced by each ASIC path.
