# Chunk Research: chunk_7480fe139022_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`  
Line range: 2664-5187

## Scope

This chunk is part of a generated AMD DCN 3.1.2 register offset header. It contains only preprocessor register-address macros and address-block comments; it defines no C functions, structs, enums, or executable logic.

The line range starts in the middle of the `dce_dc_dcbubp0_dispdec_hubpreq_dispdec` block and ends in the middle of the `dce_dc_dpp2_dispdec_dscl_dispdec` block. Within the requested range there are 2,392 `#define` lines: 1,196 register offset macros and 1,196 matching `_BASE_IDX` macros. All visible `_BASE_IDX` values are `2`, so consumers combine these offsets with DCN segment 2 through macros such as `BASE(reg..._BASE_IDX) + reg...`.

## APIs

The API surface is the set of `reg*` macro pairs consumed by AMD display code through token-pasting register-list helpers. For every visible register macro, the header also provides a same-named `_BASE_IDX` macro.

Visible DCBUBP/HUBP families:

- Continuation of `HUBPREQ0`: vblank, flip, nominal timing, per-line delivery, cursor settings, pixel/reference frequency, DRQ limit, and HUBPREQ memory power status/control offsets from `regHUBPREQ0_VBLANK_PARAMETERS_2` through `regHUBPREQ0_FLIP_PARAMETERS_6`.
- `HUBPRET0` through `HUBPRET3`: HUBPRET control, memory power, read-line control/value/status, and interrupt registers.
- `CURSOR0_0` through `CURSOR0_3`: cursor control, surface address high/low, size, position, hot spot, stereo control, destination offset, cursor memory power, and DMDATA address/control/QOS/status/software access registers.
- `DC_PERFMON7` through `DC_PERFMON10`: perf counter control/state, perfmon control, current value, high, and low registers for the HUBP-side perf monitors.
- Full repeated `HUBP1`, `HUBP2`, and `HUBP3` blocks: surface config, address/tiling config, primary/secondary viewport dimensions including chroma variants, request-size config, HUBP control/clock, VMPG config, debug registers, and DCFCLK/DPPCLK measure-window controls.
- Full repeated `HUBPREQ1`, `HUBPREQ2`, and `HUBPREQ3` blocks: surface pitch, VMID, primary/secondary and metadata surface addresses including chroma variants, surface/flip control, stereo and mirror, blank color, DCN VM aperture/context/page-table/fault settings, PTE control, TTU/QOS controls, DMDATA VM, destination/prefetch/vblank/flip/nominal timing registers, line delivery, cursor settings, DRQ limits, and memory power registers.

Visible DPP families:

- `CNVC_CFG0`, `CNVC_CFG1`, and `CNVC_CFG2`: surface pixel format, format control, floating-point conversion bias/scale, color keyer channels, alpha LUT, pre-dealpha, pre-CSC mode and matrix coefficients, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR0`, `CNVC_CUR1`, and `CNVC_CUR2`: cursor color conversion/control offsets for cursor 0.
- Complete `DSCL0` and `DSCL1` blocks: coefficient RAM tap select/data, scaler mode and tap control, DSCL control/update/autocal, horizontal and vertical filter ratios/initial phases including chroma and bottom-field variants, black color, overscan, OTG blanking, recout/MPC sizing, line-buffer format/memory/counter, memory power, and OBUF control/power.
- Partial `DSCL2` block: begins at coefficient RAM/scaler setup and reaches `regDSCL2_DSCL_UPDATE` at the chunk boundary; the remaining DSCL2 registers continue after this range.
- Complete `CM0` and `CM1` blocks: color-management control, post-CSC matrix, gamut remap mode and coefficients, output CSC matrix, output gamma control, LUT index/data/control, memory power, gamut RAM index/data, denormal/clamp/dither controls, output CSC mode, debug bits, gamut RAM and shaper RAM region tables, 3D LUT mode/index/data/read-write/normalization/offset registers, and CM test debug registers.
- `DPP_TOP0` and `DPP_TOP1`: DPP control, soft reset, CRC values/control, and host read control.
- `DC_PERFMON11` and `DC_PERFMON12`: DPP-side perf monitor counter/control/value registers.

## Control Flow

There is no runtime control flow in this chunk. The only meaningful ordering is the generated register-map ordering:

1. Address-block comments identify hardware blocks and their base addresses.
2. Each register offset macro is immediately followed by its `_BASE_IDX` macro.
3. Channelized hardware instances repeat the same logical register families with different numeric prefixes and offsets, for example `HUBPREQ1`, `HUBPREQ2`, and `HUBPREQ3`, or `CNVC_CFG0`, `CNVC_CFG1`, and `CNVC_CFG2`.

Consumers supply control flow elsewhere. Resource and DMUB code includes this header and expands register-list macros into concrete numeric addresses by adding `BASE(reg..._BASE_IDX)` to `reg...`.

## State

The chunk has no mutable state. It describes static hardware register metadata:

- Register offsets are compile-time integer constants.
- `_BASE_IDX` macros select a base segment index; every visible pair uses segment `2`.
- Address-block comments list logical block base addresses such as `0x0`, `0x370`, `0x6e0`, `0xa50`, `0x5ac`, `0xb58`, and perf monitor bases such as `0x1a74`, `0x1de4`, `0x2154`, `0x24c4`, `0x3890`, and `0x3e3c`.

The hardware state represented by these offsets is broad: HUBP surface fetch configuration, cursor and DMDATA fetch, VM/TTU/QOS programming, scaler setup, color conversion/management LUTs, CRC/debug, memory power controls, and performance counters. Actual reads, writes, locking, update sequencing, and power-state transitions are implemented outside this header.

## Dependencies

This header depends on no local declarations in this chunk, but it is useful only with surrounding AMD display register infrastructure:

- `dcn31_resource.c` includes `dcn/dcn_3_1_2_offset.h` together with `dcn_3_1_2_sh_mask.h` and defines helpers such as `SR`, `SRI`, `SRII`, and related token-pasting macros that produce register-address tables.
- `dmub_dcn31.c` includes this header and uses `REG_OFFSET_EXP(reg_name)` to compute DMUB-visible register offsets.
- The `BASE(...)` macro and generated `DCN_BASE__INST0_SEG*` constants come from ASIC-specific base headers such as `yellow_carp_offset.h`.
- Field masks and shifts for the registers named here are not in this file; consumers pair these offsets with `dcn_3_1_2_sh_mask.h`.
- Register names in this chunk must match register-list macros in display component headers; the preprocessor forms references by concatenating `reg`, block names, instance IDs, register names, and `_BASE_IDX`.

## Risks

- The chunk boundaries are not semantic boundaries. Line 2664 is already inside `HUBPREQ0`, and line 5187 leaves `DSCL2` incomplete.
- Because consumers use token pasting, a spelling change in any macro name is a compile-time API break even if the numeric value is unchanged.
- Offset and `_BASE_IDX` pairs must stay synchronized. A wrong base index would direct otherwise plausible offsets into the wrong DCN segment.
- The repeated instance blocks are highly regular but not fully identical in numeric spacing; automated edits or manual audits can miss holes and reserved offsets.
- DPP top blocks appear after the larger CM blocks while their numeric offsets are lower than adjacent CM/perfmon ranges. Consumers should rely on names and generated values, not textual order.
- CM0 and CM1 expose large indexed LUT and RAM programming surfaces. Their offset macros alone do not encode sequencing, busy/status polling, or double-buffering requirements.
- Memory-power, VM fault, QOS, TTU, cursor, and DMDATA registers can affect live display fetch behavior; safe programming rules are outside this offset header.

## Unresolved Cross-Chunk References

- The start of the `HUBPREQ0` block, including surface address, VM, TTU, prefetch, and `VBLANK_PARAMETERS_0/1`, is before this line range.
- The rest of `DSCL2`, the following `CM2` block, and later DPP instances are after this line range.
- The header guard, license, earlier global DCN blocks, and later closing `#endif` are outside this chunk.
- Field-level definitions for all visible registers are in the companion `dcn_3_1_2_sh_mask.h`, not in this offset chunk.
- Runtime users that decide when and how to program these offsets are in AMD display resource, HUBP, DPP, scaler, color-management, cursor, interrupt, and DMUB code outside this generated header.
