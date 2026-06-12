# Chunk Research: chunk_0a0c23454e63_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 56636-59160

## Scope

This chunk is a generated AMD DCN 3.0.0 register field mask/shift header slice. It contains only preprocessor definitions and register-heading comments; it does not contain functions, structs, executable statements, or standalone declarations.

The range starts in the middle of `MPCC_OGAM3_MPCC_OGAM_RAMB_START_CNTL_B` field definitions and ends in the middle of `MPC_RMU0_SHAPER_RAMB_REGION_2_3`. Most definitions have the standard shape:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The values are bit positions and bit masks used by AMD display register access helpers to pack, update, and decode hardware register fields.

## APIs And Data Defined

The chunk contributes register field constants for several Display Core Next MPC/MPCC blocks:

- Tail of `MPCC_OGAM3` output gamma RAM B programming, plus gamut remap coefficient fields.
- Full `MPCC_OGAM4` and `MPCC_OGAM5` output gamma blocks, including control, LUT index/data/control, RAM A/B piecewise-linear region descriptors, offsets, start/end parameters, and gamut remap coefficients.
- `dce_dc_mpc_mpc_cfg_dispdec`, including MPC clock control, soft reset, CRC control/selection/results, perfmon enable, bypass background color, host read control, DPP and OPP/MPCC/DWB pending status, per-pipe vertical-update lock fields, and DWB0 mux selection/status.
- `dce_dc_mpc_mpc_ocsc_dispdec`, including output mux and denorm controls for outputs 0-5, shared output CSC coefficient format, and output CSC mode/coefficient fields for outputs 0-5.
- Beginning of `dce_dc_mpc_mpc_rmu_dispdec`, including RMU mux control, RMU memory power control, RMU0 shaper control, shaper offsets/scales, shaper LUT access, RAM A region layout, and the beginning of RAM B region layout.

These macros form a low-level API for later register tables. In this tree, `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.h` references visible fields such as `MPC_RMU0_SHAPER_CONTROL`, `MPC_RMU_SHAPER_LUT_MODE`, and `MPC_RMU_SHAPER_MODE_CURRENT` through `SF(..., mask_sh)` entries. Offset constants for the same registers live in the paired `dcn_3_0_0_offset.h` file.

## Control Flow

There is no direct control flow in this header slice. Runtime control flow appears in driver code that consumes the macros:

- Register table setup maps register names and field names into typed field/mask structures.
- MPC/MPCC programming paths select an output gamma, output CSC, output mux, denorm, CRC, shaper, or RMU operation.
- The register helpers then combine a `__SHIFT` and `_MASK` value with a desired field value, perform read-modify-write operations, or read status bits.

Hardware-visible sequencing is implied by the fields, not implemented here. Examples include update locks for pipes 0-5, `*_MODE_CURRENT` status fields that reflect latched hardware state, CRC update locking and one-shot pending status, mux status fields, soft reset bits, and RMU memory power state bits.

## State And Data Effects

The macros are compile-time constants and mutate no C state by themselves. When consumed, they describe stateful hardware registers:

- `MPCC_OGAM4`/`MPCC_OGAM5` and the tail of `MPCC_OGAM3` affect output gamma lookup tables, RAM A/B region segmentation, per-channel offsets, start/end bases, slopes, and gamut remap matrices.
- MPC config fields affect clock gating/test clock selection, soft reset of MPCC/SFR/SFT blocks, CRC capture configuration and results, bypass background color, host read throttling, pending-update status, vupdate lock registers, and DWB0 routing.
- Output CSC fields affect per-output mux routing, rate/flow-control status and error acknowledgement, denormalization clamps, output CSC coefficient format, CSC mode/current mode, and paired 16-bit matrix coefficients for A/B coefficient banks.
- RMU fields affect RMU output selection/status, memory power forcing/disabling/low-power state for RMU0-2, and RMU0 shaper LUT setup and RAM region descriptors.

Correct behavior depends on callers pairing these masks with the matching register offsets and with hardware programming sequences outside this chunk.

## Dependencies

- The file-level include guard and SPDX header are outside this chunk but make this a normal C header.
- Register offsets and base indices are not defined here; they are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`.
- Higher-level AMD display code depends on these names through generated mask/shift table macros, especially under `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/`.
- The naming convention is a dependency: generated helpers expect register and field names to match exactly between offset headers, shift/mask headers, and `SF`/`SRI` macro use sites.
- Hardware documentation or the generator that produced this file is needed to validate the numeric values; the chunk itself provides no semantic comments beyond address block and register names.

## Risks And Invariants

- The chunk boundaries are not syntactically independent. Line 56636 starts after the first field of `MPCC_OGAM3_MPCC_OGAM_RAMB_START_CNTL_B`, and line 59160 stops before the masks for `MPC_RMU0_SHAPER_RAMB_REGION_2_3`.
- Any rename, missing macro, or mismatch between a `__SHIFT` and `_MASK` constant can break register field packing at compile time or, worse, silently program the wrong hardware bits.
- Many repeated register families differ only by instance number, RAM bank, channel, or coefficient bank. Mechanical edits are high risk because small copy/paste errors can target the wrong output pipe or color channel.
- Status/current fields such as mux status, `*_MODE_CURRENT`, CRC pending/enabled bits, memory power state, and pending-update bits should not be treated as ordinary write-only configuration fields by consumers.
- The LUT and PWL region fields have tightly packed bit widths: LUT offsets are generally 9-bit, region segment counts 3-bit, start values 18-bit, start segments 7-bit, end values 16-bit, and offsets often 19-bit. Callers must clamp or validate values before packing because these macros only mask bits.
- Soft reset and memory power control fields can affect broad display hardware state. Incorrect field definitions or unsequenced use in consumers can cause display corruption, hangs, stale status reads, or lost pending updates.

## Unresolved Cross-Chunk References

- The beginning of the `MPCC_OGAM3_MPCC_OGAM_RAMB_START_CNTL_B` register is before this chunk.
- The remainder of `MPC_RMU0_SHAPER_RAMB_REGION_2_3` and later RMU shaper/RMU registers are after this chunk.
- Register address definitions, base index selection, and instance mapping are in `dcn_3_0_0_offset.h`, not in this range.
- Higher-level programming order for gamma LUTs, gamut remap, output CSC, CRC, vupdate locks, mux changes, soft resets, and RMU power sequencing is implemented in display driver source outside this header.
- The generator or hardware register specification that proves these masks and shifts correct is not visible in the requested line range.
