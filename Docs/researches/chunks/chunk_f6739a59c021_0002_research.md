# Chunk Research: chunk_f6739a59c021_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`
Line range: 2689-5237

## Scope and Format

This chunk is a generated-style AMD DCN 2.1 register offset header segment. It contains C preprocessor constants, not executable code. Each hardware register has a `#define mm...` macro for the register offset and a companion `#define mm..._BASE_IDX` macro selecting the register base aperture. In this range every visible base index is `2`.

The chunk starts inside the previous `CURSOR0_1` address block with only `mmCURSOR0_1_DMDATA_SW_CNTL_BASE_IDX`, `mmCURSOR0_1_DMDATA_SW_DATA`, and `mmCURSOR0_1_DMDATA_SW_DATA_BASE_IDX` visible. It then covers complete HUBP2/HUBP3 blocks, DPP0/DPP1/DPP2 blocks, and the beginning of DPP3. The chunk ends mid-`dce_dc_dpp3_dispdec_cm_dispdec`, after `mmCM3_CM_DGAM_RAMA_END_CNTL2_B_BASE_IDX`; the rest of the CM3 color-management register map continues in the next chunk.

## API Surface

The API surface is the macro namespace exported by this header for AMDGPU display code. Consumers include other DCN register-list headers and C code that uses these symbolic names with register access helpers. The visible macro families are:

- Residual `CURSOR0_1` DMDATA software-control/data offsets from the previous block.
- HUBP performance monitors: `mmDC_PERFMON8_*`, `mmDC_PERFMON9_*`, and `mmDC_PERFMON10_*` for HUBP1, HUBP2, and HUBP3 related perf-counter control, state, counter-value, high, and low registers.
- HUBP2 and HUBP3 surface setup: `mmHUBP2_*` and `mmHUBP3_*` define surface config, address/tiling config, primary and secondary viewport starts/dimensions, request-size config, HUBP control, clock control, VMPG config, debug registers, and DCFCLK/DPPCLK measurement windows.
- HUBPREQ2 and HUBPREQ3 request programming: pitch, VMID, primary/secondary luma and chroma surface addresses, metadata addresses, surface control, flip control, flip interrupt, in-use tracking, earliest-in-use tracking, TTU/QoS registers, VM aperture and L1 TLB control, blank offsets, destination dimensions, prefetch settings, vblank/flip/nominal timing parameters, per-line delivery, cursor settings, reference-to-pixel frequency, DRQ limit, and memory power controls/status.
- HUBPRET2 and HUBPRET3 return/readline registers: control, memory power, read-line controls, interrupt, read-line value, and status.
- `CURSOR0_2` and `CURSOR0_3` cursor registers: cursor control, surface address low/high, size, position, hot spot, stereo, destination offset, cursor memory power, DMDATA address/control/QoS/status, and DMDATA software access.
- DPP top blocks for DPP0 through DPP3: `mmDPP_TOPn_DPP_CONTROL`, soft reset, CRC values/control, and host read control.
- CNVC config blocks for DPP0 through DPP3: surface pixel format, format control, fixed-point conversion bias/scale per color channel, color-keyer control and channel values, and alpha 2-bit LUT.
- CNVC cursor blocks for DPP0 through DPP3: cursor0 control, two cursor colors, and FP scale/bias.
- DSCL scaler blocks for DPP0 through DPP3: coefficient RAM selection/data, scaler mode/taps, DSCL control, 2-tap/manual replication, horizontal/vertical ratios and init values including chroma variants, black offset, update/autocal, overscan, OTG blanking, RECOUT/MPC dimensions, line-buffer format and memory control/status, OBUF control, and OBUF memory power control.
- CM color-management blocks for DPP0 through DPP2, plus the start of DPP3 CM: CSC and gamut-remap matrices, bias registers, degamma LUT and RAM A/B piecewise controls, blend gamma LUT and RAM A/B controls, HDR multiplier, CM memory power controls/status, dealpha and coefficient format, shaper LUT and RAM A/B controls, 3D LUT control/data/output normalization and offsets, and CM debug index/data.
- DPP performance monitors: `mmDC_PERFMON11_*`, `mmDC_PERFMON12_*`, and `mmDC_PERFMON13_*` for DPP0, DPP1, and DPP2.

## Control Flow

There is no runtime control flow in this chunk. Its effective compile-time flow is macro substitution:

1. Driver code includes DCN ASIC register headers.
2. Register-list macros elsewhere refer to symbolic names such as `mmHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS` or `mmCM1_CM_3DLUT_DATA`.
3. The preprocessor substitutes the numeric offset and companion base index.
4. AMDGPU register access helpers combine the base index and offset with the selected ASIC register aperture.
5. Runtime code performs MMIO reads/writes against the resulting address.

Ordering is still important for maintainability and generation parity. Blocks are laid out by addressBlock comments and repeated hardware instances: HUBP/HUBPREQ/HUBPRET/CURSOR for pipe instances 2 and 3, then DPP sub-blocks for instances 0 through 3. Within each block, offsets generally increase monotonically with deliberate gaps where reserved or absent registers are not defined.

## State and Hardware Contracts

The persistent state encoded here is a hardware register map. Each macro binds a stable symbolic register name to a numeric offset for DCN 2.1. The `_BASE_IDX` companion is part of the same contract; every visible register in this range maps to base index `2`, even when the addressBlock comment reports different logical base addresses.

The HUBP/HUBPREQ/HUBPRET/cursor macros describe per-pipe display memory fetch state: surface addresses, metadata addresses, viewport geometry, tiling, VM aperture/TLB controls, timing and prefetch parameters, flip state, cursor/DMDATA state, and memory power state. These offsets are consumed by plane programming, page flips, cursor updates, watermarks, VM setup, and power-management paths.

The DPP macros describe per-pipe pixel processing state. DPP top controls cover enable/reset/CRC/host-read state. CNVC controls describe format conversion and color keying. DSCL controls describe scaling ratios, taps, overscan, line-buffer, output-buffer, and memory power state. CM controls describe color-space conversion, gamut remap, degamma, blend gamma, shaper LUTs, 3D LUTs, HDR multiplier, debug access, and related memory power state. The repeated DPP0/DPP1/DPP2/DPP3 naming pattern implies that driver tables can index equivalent registers across hardware instances.

Performance-monitor macros expose state for DC perf counters associated with HUBP and DPP blocks. These register names provide counter configuration, current count, state, and high/low value access, but the event meanings and bitfields are not defined in this offset header.

## Dependencies

This header depends on the wider AMDGPU DCN register-header set:

- Matching shift/mask headers define the bitfields for the same register names; this offset file only provides addresses.
- Register-list and block-construction headers in the DCN driver are expected to assemble per-instance tables from these `mm...` names and `_BASE_IDX` companions.
- AMDGPU MMIO helper code depends on the base-index convention to translate these offsets into the correct register aperture.
- The generated addressBlock comments imply an upstream ASIC register database; preserving generated names and ordering is important if the file is regenerated.
- Runtime users depend on display pipeline concepts outside this chunk: HUBP fetch, HUBPREQ request scheduling, HUBPRET return/readline handling, cursor/DMDATA, DPP top, CNVC, DSCL, CM, and DC perfmon.

## Risks

The main risk is silent hardware misprogramming from an incorrect offset or base index. A one-value change can redirect a write from one display register to another, causing visible corruption, failed flips, bad scaling/color output, cursor failures, MMIO readback mismatches, hangs, or power-management regressions.

The repeated instance pattern creates copy/paste and generation risks. HUBP2 and HUBP3, and DPP0 through DPP3, have nearly identical register families with different offsets. Accidentally using the wrong instance suffix or carrying an offset from a neighboring instance would compile cleanly but program the wrong pipe.

Partial chunk boundaries are a documentation and review risk. The range starts after the `CURSOR0_1` block began and ends before the `CM3` block completes. Any whole-block reasoning for those two blocks requires adjacent chunks.

Offset gaps should not be normalized away. The visible numeric sequences intentionally skip addresses in several blocks, likely for reserved or unsupported registers. Tools or manual edits that assume dense sequences may introduce nonexistent register macros.

This file does not expose bit widths, access permissions, reset values, side effects, or required programming order. Those details must be resolved from corresponding mask/shift headers, hardware documentation, or driver code before making behavioral claims.

## Unresolved Cross-Chunk References

Earlier chunks are needed to see the start of `dce_dc_dcbubp1_dispdec_cursor0_dispdec`, including the addressBlock comment and preceding `CURSOR0_1` cursor and DMDATA registers that this chunk only finishes.

Later chunks are needed to finish `dce_dc_dpp3_dispdec_cm_dispdec`. This chunk stops during the `CM3_CM_DGAM_RAMA_*` sequence, before the remaining DGAM RAMA/RAMB regions, blend gamma, shaper, 3D LUT, memory power, debug, and likely DPP3 perfmon definitions.

Whole-file context is required to verify that all repeated instance families are complete across HUBP0/HUBP1 and DPP4/DPP5 or other DCN blocks, and to connect these offsets to the matching shift/mask definitions used by register programming code.
