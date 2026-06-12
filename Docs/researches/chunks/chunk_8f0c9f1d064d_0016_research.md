# Chunk Research: chunk_8f0c9f1d064d_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 37208-39670

## Scope

This chunk is a generated AMD DCE 12.0 register bitfield header slice. It contains only preprocessor constants: field shift positions and bit masks for display encoder (`DIG*`) and DisplayPort (`DP*`) register blocks. There are no C functions, structs, enums, inline helpers, or executable statements in this range.

The range starts inside the `DIG0_DIG_RANDOM_PATTERN_SEED` block: line 37207, just before the chunk, defines `DIG_RANDOM_PATTERN_SEED__SHIFT`; this chunk begins at `DIG_RAN_PAT_DURING_DE_ONLY__SHIFT` and includes both masks for that register. The range ends inside `DIG2_AFMT_ISRC2_0`: it includes the four `AFMT_UPC_EAN_ISRC16..19` shift definitions, while the matching mask definitions are immediately after the chunk at lines 39671-39674.

## APIs And Data Defined

- The exported surface is a large set of macros named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Within the requested range there are 1,080 visible `_SHIFT` macros and 1,077 visible `_MASK` macros. The imbalance is from the chunk ending before the four `DIG2_AFMT_ISRC2_0` masks and starting after one `DIG0_DIG_RANDOM_PATTERN_SEED` shift.
- The chunk covers the tail of the `dce_dc_dig0_dispdec` block, including DIG0 FIFO status, HDMI packet/control/status fields, AFMT audio/infoframe/channel-status fields, TMDS backend controls, DIG backend controls, lane enable, and AFMT control.
- It covers the full visible `dce_dc_dp0_dispdec` block for `DP0`, including DP link control, pixel format, MSA colorimetry/timing/VBID, stream control, DPHY training/symbol/scrambler/CRC/fast-training fields, secondary-data packet controls, and MST/MSE slot allocation/status fields.
- It covers the full visible `dce_dc_dig1_dispdec` and `dce_dc_dp1_dispdec` repetitions. The DIG1 and DP1 field layouts mirror the DIG0/DP0 definitions in this chunk, with register-name prefixes changed to `DIG1_` and `DP1_`.
- It begins `dce_dc_dig2_dispdec`, covering `DIG2_DIG_FE_CNTL`, output CRC, clock/test/random pattern, FIFO status, HDMI control/status/packet controls, HDMI infoframe/generic packet controls, HDMI GC, AFMT audio packet control2, and AFMT ISRC1 blocks through the first half of `DIG2_AFMT_ISRC2_0`.

These macros are a compile-time hardware register contract. Consumers normally combine a mask and shift to extract a field from a 32-bit MMIO register value or to insert an encoded field value before writing a register.

## Control Flow

There is no runtime control flow in the chunk. The only ordering is declarative:

- Comment lines name a hardware register or address block.
- Each register block lists all shift constants first, followed by matching mask constants.
- Repeated display engines follow a mechanical pattern: DIG0/DP0, then DIG1/DP1, then the start of DIG2.

Runtime control flow is supplied by drivers that include this header, such as AMD display timing, GPIO, IRQ, resource, hardware-sequencer, and amdgpu code paths that include `dce/dce_12_0_sh_mask.h`. Those users decide when to read, mask, shift, and write hardware registers; this chunk only supplies numeric constants.

## State And Data Effects

- The chunk mutates no state and allocates no data objects.
- It defines preprocessor constants with no storage, so there is no link-time symbol ownership.
- The constants indirectly affect hardware state when included code writes DCE/DIG/DP registers. Incorrect field positions here would cause callers to set or read the wrong hardware bits.
- Field families visible here affect encoder and transport state including HDMI deep color, HDMI/AFMT infoframe transmission, audio clock regeneration packet fields, IEC 60958 channel-status words, audio CRC/ramp controls, TMDS control patterns, DP link/PHY training, DP secondary packet enables, and DP MST slot allocation.

## Dependencies

- The chunk depends on the file-level include guard and copyright/license/header context before line 37208.
- It depends on the generated register-name convention shared with companion DCE 12.0 headers, especially address headers that define register offsets and driver helper tables that pair offsets with these masks/shifts.
- The numeric values use 32-bit-style hex masks with an `L` suffix; consumers must use integer types wide enough for masks such as `0x80000000L` and `0xC0000000L`.
- The macros are consumed through normal C preprocessing. There is no type checking that a `DIG0_*` field is used only with the matching `DIG0_*` register offset, so correctness depends on naming discipline and generated-table consistency.
- Similar macro names also appear in other ASIC-generation headers under `include/asic_reg/dcn/`, but those are separate hardware contracts and can differ in field availability or bit positions.

## Risks

- Boundary risk: this chunk is not self-contained. The opening `DIG0_DIG_RANDOM_PATTERN_SEED` register begins before the chunk, and the closing `DIG2_AFMT_ISRC2_0` masks are after the chunk.
- Generated-header drift is high impact. A one-bit shift or mask typo would compile cleanly but can corrupt hardware programming for display outputs.
- The large repeated DIG/DP patterns make copy/paste or generator errors hard to review manually; DIG0, DIG1, and DIG2 blocks must remain aligned with their corresponding register offset definitions.
- Some comment-only register markers, such as `DIG0_AFMT_INTERRUPT_STATUS`, `DIG1_AFMT_INTERRUPT_STATUS`, and `DIG2_AFMT_INTERRUPT_STATUS`, have no field macros in this chunk. That may be intentional if the register has no named fields here, but downstream tooling should not assume every comment marker is followed by definitions.
- Signedness and width assumptions matter for high-bit masks. On platforms or tools where `long` width or signed interpretation is relevant, callers should cast through the existing register access helpers rather than performing ad hoc signed arithmetic with these constants.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `DIG0_DIG_RANDOM_PATTERN_SEED`, plus earlier DIG0 frontend/output CRC/clock/test-pattern fields needed for a complete DIG0 register inventory.
- The following chunk contains the `DIG2_AFMT_ISRC2_0` masks and the rest of the DIG2 AFMT/HDMI/TMDS/DP2-style continuation, if present in the generated file.
- File-level consumers and register offset definitions are outside this chunk, so this report cannot verify every mask/shift pair against the corresponding MMIO address macro.
- Whole-file synthesis should reconcile this chunk with adjacent generated repetitions to confirm that all DIG instances and DP instances have complete, consistently ordered field blocks.
