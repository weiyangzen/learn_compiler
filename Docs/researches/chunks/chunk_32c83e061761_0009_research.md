# Chunk Research: chunk_32c83e061761_0009

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 20122-22636

## Scope

This chunk is a generated AMD DCN 3.1.5 register shift/mask header segment. It contains only preprocessor constants and register-block comments; there are no C functions, types, runtime branches, or direct MMIO operations here. The constants define bit shifts and masks for color management, DPP3 top controls, DC performance monitors, MPC/MPCC composition controls, MPCC output gamma LUT programming, and gamut remap coefficients.

The chunk starts in the middle of `CM3_CM_SHAPER_RAMB_REGION_0_1` and ends in the middle of `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_6_7`, so both edge register definitions are partial within this chunk.

## APIs And Data Surface

- Public API shape is macro-only: each register field is exported as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The first section completes most of the `CM3` color-management shaper RAM B region table, including exponential-region LUT offsets and segment counts for regions 0-33, followed by memory power control/status for shaper and HDR 3D LUT RAM.
- `CM3_CM_3DLUT_*` macros expose 3D LUT mode, size, current mode, index, packed 16-bit data words, 30-bit data path, read/write control, output normalization factor, and RGB output offsets.
- `CM3_CM_TEST_DEBUG_INDEX` and `CM3_CM_TEST_DEBUG_DATA` expose debug index/data access fields for the CM3 block.
- `DPP_TOP3_*` macros cover DPP instance 3 top-level control, soft reset, CRC value registers, CRC control, and host-read control.
- `DC_PERFMON14_*` and `DC_PERFMON15_*` define performance counter control/state/value fields for the DPP3 and MPC perfmon address blocks respectively.
- `MPCC0` through `MPCC3` macros expose mixer/compositor per-channel selection and state: top/bottom source selection, OPP ID, alpha/blend/pre-multiplied-alpha/shared-bottom controls, stereo/side-by-side control, update-lock selection, top/bottom gain, background color, memory power control, and busy/idle/status flags.
- `MPC_*` macros expose global MPC controls: clock and soft reset fields, CRC selection/results, perfmon event selection, bypass background color, host read, DPP pending status, pending-status misc fields, VUPDATE lock set fields for sets 0-3, and DWB0 mux selection.
- `MPCC_OGAM0` and `MPCC_OGAM1` are complete in this chunk for output gamma control, indexed LUT access, RAM A/B piecewise region descriptors, gamut-remap coefficient format/mode, and two banks of gamut-remap matrix coefficients.
- `MPCC_OGAM2` starts here and is complete through RAM A plus the early RAM B region descriptors up to the partial `RAMB_REGION_6_7` block.

## Control Flow

There is no executable control flow. Runtime control flow is implied by consumers that include this header and use these masks with register read/modify/write helpers. Typical implied flows visible from the field groups are:

- Program LUT-style blocks by selecting a mode, setting an index, then writing packed data and toggling the relevant write/read enable fields.
- Configure piecewise gamma/shaper curves by programming per-channel start, start-slope, start-base, end, end-slope, offset, and region descriptors across RAM A and RAM B banks.
- Coordinate display update timing by assigning MPCC update locks and MPC VUPDATE lock sets before enabling or changing composition paths.
- Inspect or gate hardware activity by reading busy/status, perfmon counter state/value, pending-status, CRC result, and memory power status fields.
- Reset or clock-control subblocks through DPP and MPC soft reset/clock control masks before or after programming dependent registers.

## State

- State represented here is hardware register state, not in-memory driver state.
- Fields cover persistent programmed display pipeline configuration: DPP top controls, MPCC blend topology, OPP mapping, background color, gamma LUT contents, gamut remap matrices, CRC routing, and perfmon event selection.
- Several fields are status/state readbacks: `*_STATUS`, `*_PENDING_STATUS*`, `*_PERFCOUNTER_STATE`, `*_PERFMON_*VALUE*`, `*_CRC_RESULT*`, `*_CM_3DLUT_MODE_CURRENT`, and memory power state fields.
- Many values are packed fields inside one 32-bit register. Examples include two 16-bit data or coefficient halves per register, two region descriptors per region register, and multi-bit mode/status values sharing a register with single-bit enables.

## Dependencies

- This header depends on matching address definitions elsewhere, normally companion DCN 3.1.5 offset/header files. These macros are only field shifts/masks and do not identify register addresses by themselves.
- Consumers depend on AMD DC register helper macros/functions that combine address, shift, and mask definitions for read/modify/write operations.
- The naming ties this chunk to DCN 3.1.5 display IP blocks: `CM3`, `DPP_TOP3`, `DC_PERFMON14`, `DC_PERFMON15`, `MPC`, `MPCC[0-3]`, and `MPCC_OGAM[0-2]`.
- The repeated MPCC/OGAM register families imply generated hardware schema consistency with adjacent chunks for other MPCC/OGAM instances and the remainder of `MPCC_OGAM2`.

## Risks

- The line range cuts through macro groups. Treating this chunk as a standalone complete register surface would miss the first two fields of `CM3_CM_SHAPER_RAMB_REGION_0_1` and the trailing mask fields plus later RAM B regions for `MPCC_OGAM2`.
- Manual edits are high risk because field names, shifts, and masks must exactly match the hardware register specification. A single incorrect bit position can corrupt display color, blending, reset, lock, or status handling.
- Similar repeated names across MPCC instances and OGAM RAM banks make copy/paste or generated-diff mistakes hard to spot by review alone.
- Some fields are control/status pairs or banked LUT controls; using a mask without the expected sequencing in driver code may cause stale reads, partial LUT programming, or changes landing outside the intended update lock.
- Perfmon and CRC fields are diagnostic but can affect measurement validity if counters are reset, cleared, or selected inconsistently.

## Unresolved Cross-Chunk References

- Lines immediately before this chunk contain the beginning of `CM3_CM_SHAPER_RAMB_REGION_0_1`, including at least the region 0 shift definitions that are not visible here.
- Lines after this chunk continue `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_6_7` and likely the remaining `MPCC_OGAM2` RAM B regions and gamut-remap fields.
- Address macros for all registers are outside this chunk and must be resolved from companion DCN 3.1.5 register offset headers.
- Driver call sites that use these macros are outside this file; this chunk alone cannot identify which fields are actively used, deprecated, or only generated for completeness.
