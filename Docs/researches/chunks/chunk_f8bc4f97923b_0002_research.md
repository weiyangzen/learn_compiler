# Chunk Research: chunk_f8bc4f97923b_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`
Line range: 2667-5205

## Scope

This chunk is a generated DCN 3.0.0 register-offset header segment. It defines C preprocessor macros for MMIO register offsets and their `_BASE_IDX` selector values. There are no functions, structs, enums, or executable statements in this range; the "API" exposed by the chunk is the set of `mm...` symbols consumed by AMD display register-list macros and low-level register access helpers.

The range starts in the tail of a previous `DC_PERFMON7` block and ends in the middle of the `CM1` color-management block. Most macros in this chunk have the shape:

```c
#define mm<block/register> 0x....
#define mm<block/register>_BASE_IDX 2
```

The `_BASE_IDX` value is consistently `2` in this chunk, so consumers must combine these offsets with the correct display IP base segment rather than treating them as standalone CPU physical addresses.

## Register Blocks Covered

The chunk covers these address blocks and macro families:

- Lines 2667-2677: tail of `DC_PERFMON7`, including `PERFMON_CNTL2`, counter current-value, high, and low registers. The start of this perfmon block is outside this chunk.
- Lines 2680-2950: HUBP instance 2 blocks at base `0x6e0`: `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON8`.
- Lines 2974-3265: HUBP instance 3 blocks at base `0xa50`: `HUBP3`, `HUBPREQ3`, `HUBPRET3`, `CURSOR0_3`, and `DC_PERFMON9`.
- Lines 3268-3559: HUBP instance 4 blocks at base `0xdc0`: `HUBP4`, `HUBPREQ4`, `HUBPRET4`, `CURSOR0_4`, and `DC_PERFMON10`.
- Lines 3562-3853: HUBP instance 5 blocks at base `0x1130`: `HUBP5`, `HUBPREQ5`, `HUBPRET5`, `CURSOR0_5`, and `DC_PERFMON11`.
- Lines 3856-4545: DPP instance 0 blocks: `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`, and `DC_PERFMON12`.
- Lines 4548-5205: DPP instance 1 blocks: `DPP_TOP1`, `CNVC_CFG1`, `CNVC_CUR1`, `DSCL1`, and the first part of `CM1` through `CM1_CM_3DLUT_OUT_NORM_FACTOR`.

The repeated HUBP blocks define surface layout, viewport, request sizing, VM, timing/prefetch, cursor, and performance counter registers for hardware pipes 2-5. The DPP blocks define top-level DPP control/CRC, converter config, cursor color conversion, scaler, line buffer, overscan, color-management matrix/LUT/gamma/shaper, memory power, 3D LUT, and perfmon registers for DPP pipes 0-1.

## APIs and Consumers

The public API is macro-based. Important families include:

- `mmHUBP{2..5}_...`: hub pipe viewport, tiling, request size, clock, VMPG, debug, and measurement registers.
- `mmHUBPREQ{2..5}_...`: surface pitch/address/meta-address, flip control/status, TTU/QoS, VM aperture/TLB, vblank/flip/nominal timing, delivery, cursor request, and memory power registers.
- `mmHUBPRET{2..5}_...`: return/read-line control, interrupt, value, and status registers.
- `mmCURSOR0_{2..5}_...`: cursor surface address, size, position, hot spot, stereo, destination offset, memory power, and DMDATA registers.
- `mmDPP_TOP{0,1}_...`: DPP control, reset, CRC, and host read registers.
- `mmCNVC_CFG{0,1}_...` and `mmCNVC_CUR{0,1}_...`: format conversion, alpha/color keyer, pre-CSC, pre-degamma/realpha, cursor colors, and FP scale/bias.
- `mmDSCL{0,1}_...`: scaler coefficient RAM, modes, taps, ratios, init values, black color, update/autocal, overscan, OTG blanking, recout/MPC size, line buffer, and memory power.
- `mmCM{0,1}_...`: post-CSC, gamut remap, bias, gamma correction, blending gamma, shaper LUT, 3D LUT, HDR multiplier, memory power, and debug registers.
- `mmDC_PERFMON{7..12}_...`: display performance counter setup and value registers.

Observed consumers include DCN30/302 display code that includes both `dcn_3_0_0_offset.h` and the paired `dcn_3_0_0_sh_mask.h`. Resource setup builds register arrays with macros such as `DPP_REG_LIST_DCN30(id)` and `HUBP_REG_LIST_DCN30(id)`, which expand via `SRI(...)`-style helpers into these `mm...` symbols and matching `_BASE_IDX` values. Runtime DPP and HUBP code then uses those arrays through `REG_SET`, `REG_UPDATE`, and related register helper macros.

## Control Flow

There is no direct control flow in this chunk. The effective runtime flow is indirect:

1. DCN resource initialization instantiates register tables for each supported pipe instance.
2. Register-list macros select instance-specific symbols such as `mmHUBPREQ3_DCSURF_PRIMARY_SURFACE_ADDRESS` or `mmCM1_CM_GAMCOR_LUT_DATA`.
3. Hardware programming paths call register helpers with abstract register names.
4. The helpers use the generated offset and base index to access MMIO.

Because all behavior is indirect, correctness depends on macro naming consistency with the consumer register-list macros.

## State

The macros represent hardware state, not C-owned state. Main state categories visible in this range are:

- Plane surface state: tiling, pitch, primary/secondary luma/chroma addresses, metadata addresses, in-use and earliest-in-use tracking.
- Flip and timing state: flip controls, flip/vblank/nominal timing parameters, destination dimensions, per-line delivery, reference-to-pixel frequency ratios, DRQ limits.
- VM/QoS state: VMID settings, system aperture low/high, L1 TLB control, DMDATA VM control, TTU/QoS registers.
- Cursor state: cursor address, size, position, hot spot, stereo, DMDATA, colors, and FP scaling/bias.
- DPP/scaler state: pixel format, converter controls, pre-CSC, scaler coefficients and ratios, line buffer format, overscan, recout, MPC sizing.
- Color pipeline state: post-CSC, gamut remap, gamma correction RAM A/B regions, blending gamma RAM A/B regions, shaper LUT/RAM, 3D LUT, HDR multiplier, dealpha, and coefficient format.
- Power/debug/performance state: memory power controls/status for HUBPREQ/HUBPRET/cursor/DSCL/CM, debug index/data, CRC, host read, and perfmon counters.

## Dependencies

This chunk depends on:

- The include guard and file-level context defined before this range.
- Adjacent register-offset chunks for incomplete blocks at the start and end of the requested range.
- The paired shift/mask header `dcn_3_0_0_sh_mask.h`, which defines bit fields for these register offsets.
- Display IP base definitions outside this file, since `_BASE_IDX` alone does not encode the full MMIO address.
- AMD display resource and hardware block code that expects exact generated macro names, especially `dcn30_resource.c`, `dcn30_dpp.h`, HUBP register-list definitions, and register helper macros.

## Risks

- This is generated hardware-definition data. A single wrong offset or `_BASE_IDX` can silently program the wrong MMIO register and cause display corruption, hangs, bad memory fetches, or power-management failures.
- The repeated instance patterns make copy/paste or generator drift hard to spot. HUBP2-5 and DPP0-1 have mostly parallel names with different offsets; an instance suffix mismatch would compile but target another pipe.
- The chunk boundary is mid-block at both ends. Any per-chunk analysis or transformation that assumes complete blocks would miss the beginning of `DC_PERFMON7` and the remainder of `CM1`.
- Some register families have paired luma/chroma or RAM A/RAM B variants. Dropping one variant would likely affect YUV/planar formats, stereo/cursor paths, gamma programming, or LUT double-buffering.
- DPP color-management macros are very dense. Consumer code often programs only selected LUT region endpoints rather than every region macro, so apparent unused macros may still be required for future or alternative paths.
- All offsets in this range use `_BASE_IDX 2`; changing that mechanically without checking the display IP base map would be high risk.

## Unresolved Cross-Chunk References

- `DC_PERFMON7` starts before line 2667. The earlier registers for `PERFCOUNTER_CNTL`, `PERFCOUNTER_STATE`, and `PERFMON_CNTL` are outside this chunk.
- HUBP instances 0-1 are outside this chunk, likely in earlier chunks. They are needed to confirm the full six-pipe pattern used by `hubp_regs(0)` through `hubp_regs(5)`.
- DPP instance 1 `CM1` continues after line 5205 with remaining 3D LUT output offsets/debug registers and then `DC_PERFMON13`; those are outside this chunk.
- DPP instances 2-5, OPP, MPC, DCCG, DSC, DMUB, IRQ, and GPIO-related offsets are outside this range but share the same header and consumers.
- Bitfield meanings are not defined here; they must be resolved through `dcn_3_0_0_sh_mask.h` and the relevant hardware programming code.
