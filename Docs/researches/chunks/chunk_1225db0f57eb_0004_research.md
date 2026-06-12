# Chunk Research: chunk_1225db0f57eb_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`
Line range: 7674-10252

## Scope

This chunk is a generated-style AMD DCN 3.1.2 register offset header segment. It defines preprocessor macros for MMIO register offsets and paired `_BASE_IDX` selector values. There are no C functions, structs, enums, executable statements, or local include directives in this span.

The chunk contains 1193 value macros and 1194 `_BASE_IDX` macros. The one extra base-index macro is because line 7674 is the `_BASE_IDX` half of `regMPC_RMU1_SHAPER_CONTROL`, whose value macro is immediately before the chunk at line 7673.

## APIs And Macro Surface

The exported API is entirely macro-based. Consumers include this header and pass names such as `regOTG0_OTG_H_TOTAL` or `regDP0_DP_LINK_CNTL` into AMD display register access tables/helpers. Each register usually appears as:

- `reg<block>_<register>`: a numeric register offset, typically hexadecimal.
- `reg<block>_<register>_BASE_IDX`: a register aperture/base selector used with the offset.

Macro families visible in this range:

- `MPC`: tail of RMU1 shaper/3DLUT programming, base index `3`, offsets around `0x06c3..0x0701` plus the starting `_BASE_IDX` for `regMPC_RMU1_SHAPER_CONTROL`.
- `ABM0` through `ABM3`: backlight/panel ambient-light and PWM registers, 60 value macros per instance, offsets `0x0e7a..0x0f79`, base index `2`.
- `DPG0` through `DPG3`: display pipe generator controls/status, 8 value macros per instance, base index `2`.
- `FMT0` through `FMT3`: output formatter clamp, bit-depth, dithering, CRC, and 4:2:2 controls, 13 value macros per instance, base index `2`.
- `OPPBUF0` through `OPPBUF3`: output pixel processor buffer controls, 4 value macros per instance, base index `2`.
- `OPP`: pipe controls, pipe CRC registers, top clock/ABM controls, 26 value macros total across pipe instances and top-level controls, base index `2`.
- `DSCRM0` through `DSCRM2`: DSC forward config single-register instances, base index `2`.
- `DC`: performance monitor 16 and 17 counter/control registers, base index `2`.
- `ODM0` through `ODM3`: OPTC input/global/mux controls, 8 value macros per instance, base index `2`.
- `OTG0` through `OTG3`: timing generator controls and status, 105 value macros per instance, base index `2`.
- `DWB`, `GSL`, `OPTC`, `ODM`: OPTC miscellaneous source select, clock, memory power, and spare registers, base index `2`.
- `HPD0` through `HPD4`: hot-plug-detect interrupt/status/filter controls, 5 value macros per instance, base index `2`.
- `DP0` and `DP1`: DisplayPort link, stream, MSA, secondary data packet, MST, debug, and GSP status registers, 78 value macros per instance, base index `2`.
- `DIG0` and partial `DIG1`: digital encoder front-end, HDMI, AFMT, TMDS, and version registers. `DIG0` has 52 value macros in this chunk; `DIG1` has 51 value macros because its final `FORCE_DIG_DISABLE` pair begins just after the chunk.

## Address Blocks

The chunk is organized by generated `addressBlock` comments. The main blocks are:

- `dce_dc_opp_abm0_dispdec` through `dce_dc_opp_abm3_dispdec`, with base addresses `0x0`, `0x104`, `0x208`, and `0x30c`.
- Per-pipe OPP blocks for `dpg`, `fmt`, `oppbuf`, `opp_pipe`, and `opp_pipe_crc` instances 0-3, with instance base strides `0x0`, `0x168`, `0x2d0`, and `0x438`.
- `dce_dc_opp_dscrm0_dispdec` through `dce_dc_opp_dscrm2_dispdec`, with small base offsets `0x0`, `0x4`, and `0x8`.
- `dce_dc_opp_opp_top_dispdec` and `dce_dc_opp_opp_dcperfmon_dc_perfmon_dispdec`.
- `dce_dc_optc_odm0_dispdec` through `dce_dc_optc_odm3_dispdec`, with base addresses `0x0`, `0x40`, `0x80`, and `0xc0`.
- `dce_dc_optc_otg0_dispdec` through `dce_dc_optc_otg3_dispdec`, with base addresses `0x0`, `0x200`, `0x400`, and `0x600`.
- `dce_dc_optc_optc_misc_dispdec` and `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec`.
- `dce_dc_dio_hpd0_dispdec` through `dce_dc_dio_hpd4_dispdec`, with base addresses `0x0`, `0x20`, `0x40`, `0x60`, and `0x80`.
- `dce_dc_dio_dp0_dispdec` and `dce_dc_dio_dp1_dispdec`, with base addresses `0x0` and `0x400`.
- `dce_dc_dio_dig0_dispdec` and `dce_dc_dio_dig1_dispdec`, with base addresses `0x0` and `0x400`.

## Control Flow

There is no runtime control flow. Compile-time behavior is simple textual substitution by the C preprocessor. Higher-level display code determines control flow by selecting macro names for a specific DCN version and hardware instance.

The only sequencing inside the chunk is declarative ordering:

- Register offset macros are paired with `_BASE_IDX` macros.
- Hardware instances are emitted in repeated address-block groups.
- Multi-instance blocks generally preserve instance stride and field ordering, making table-style use possible in companion headers or source files.

## State Model

The chunk does not own mutable software state. It describes hardware register state locations. Runtime state lives in the display engine hardware and in drivers that read/write these offsets.

Important state categories represented by these offsets include:

- MPC RMU1 shaper LUT, RAM region, and 3DLUT programming state.
- ABM ambient light, PWM, current target, debug, coefficient, backlight, and master-lock state.
- OPP pipeline control, CRC generation/results, formatter clamp/dither/bit-depth, buffer, and DSC forward configuration state.
- OPTC/ODM/OTG timing state including totals, blanks, syncs, vertical counts, triggers, stereo, CRC, vupdate/vready, memory power, source select, and performance counters.
- HPD interrupt/status/filter state for connector hot-plug handling.
- DP link/video stream/MSA/MST/secondary-data/debug/GSP state.
- DIG HDMI/audio/infoframe/generic-packet/AFMT/TMDS encoder state.

## Dependencies And Integration

This header is included by at least these AMD display components in this repository:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`

The macros in this chunk are expected to line up with companion mask/shift headers for DCN 3.1.2 and with register-list macros in the DCN 3.1 display code. Register access helpers likely combine `<offset, base_idx, mask, shift>` metadata to perform MMIO reads/writes.

The values also have cross-version parallels in neighboring generated headers such as `dcn_3_1_5_offset.h`, `dcn_3_1_6_offset.h`, `dcn_3_2_0_offset.h`, and later DCN families. Those headers should not be assumed interchangeable: some DP offsets differ across versions even when macro names match.

## Risks

- This is generated hardware contract data. A wrong value or `_BASE_IDX` can silently redirect MMIO access to the wrong register aperture.
- The chunk boundary splits register pairs: line 7674 contains `regMPC_RMU1_SHAPER_CONTROL_BASE_IDX` without the matching value macro, and line 10252 ends before `regDIG1_FORCE_DIG_DISABLE`. Chunk-level tools must preserve adjacent context when validating pairs.
- Repeated instance blocks invite copy/paste or generator drift. Instance stride consistency should be validated against the authoritative hardware register database, not inferred only from this file.
- Most macros use base index `2`, while MPC RMU1 uses base index `3`. Treating the whole chunk as one aperture would break MPC register accesses.
- `DIG0` and `DIG1` are parallel but not fully symmetrical inside this chunk because `DIG1_FORCE_DIG_DISABLE` is in the next chunk.
- Offset ordering is mostly monotonic within address blocks, but global order is grouped by hardware blocks rather than strictly sorted by numeric address. Consumers should not infer a contiguous register range from adjacent lines.

## Unresolved Cross-Chunk References

- Previous chunk: `regMPC_RMU1_SHAPER_CONTROL` at line 7673 pairs with `regMPC_RMU1_SHAPER_CONTROL_BASE_IDX` at line 7674 in this chunk.
- Previous chunk: the RMU0 shaper and 3DLUT block immediately precedes this range; whole-file research should compare RMU0 and RMU1 symmetry.
- Next chunk: `regDIG1_FORCE_DIG_DISABLE` and its `_BASE_IDX` at lines 10253-10254 complete the `DIG1` block started in this chunk.
- Next chunk: `dce_dc_dio_dp2_dispdec` starts at line 10257, so DP/DIG instance coverage continues beyond this chunk for additional link/encoder instances.
- Companion headers outside this chunk are needed to resolve bit fields, masks, shifts, register-list aggregation macros, and actual read/write helper usage.
