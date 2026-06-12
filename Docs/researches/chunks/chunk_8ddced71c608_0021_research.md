# Chunk Research: chunk_8ddced71c608_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 48877-51626

## Scope

This chunk is part of a generated AMDGPU NBIO 6.1 register shift/mask header. It does not define functions, types, storage, or executable logic. Its API surface is a set of C preprocessor constants for register bitfield extraction and composition, following the local naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers are expected to include this header with companion address headers and use the constants when reading, writing, or composing MMIO/SMN register values for NBIO/DWC E12MP PHY common digital registers.

## APIs And Macro Families

The dominant API family in this chunk covers repeated 16-bit `DATA` fields for `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MEM_*` registers. Each memory row visible here maps the whole 16-bit register payload to:

- `__DATA__SHIFT 0x0`
- `__DATA_MASK 0xFFFFL`

Visible memory blocks are:

- Tail of `MEM_CMN3_B2`, continuing from prior lines with `R21` mask at line 48877 and complete `R22` through `R31` definitions.
- Complete 32-row banks for `MEM_CMN3_B3` through `MEM_CMN3_B7`.
- Complete 32-row banks for `MEM_CMN4_B0` through `MEM_CMN4_B7`.
- Complete 32-row banks for `MEM_CMN5_B0` through `MEM_CMN5_B7`.
- Complete 32-row banks for `MEM_CMN6_B0` through `MEM_CMN6_B6`.

At the end of the chunk, the register family changes from raw common memory rows to named common digital control fields:

- `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_CMN_CTL`
  - `PHY_FUNC_RST`: bit 0, mask `0x0001L`.
  - `RESERVED_15_1`: bits 1-15, mask `0xFFFEL`.
- `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MPLLA_BW_OVRD_IN`
  - `MPLLA_BW_OVRD_VAL`: bits 0-10, mask `0x07FFL`.
  - `MPLLA_BW_OVRD_EN`: bit 11, mask `0x0800L`.
  - `RESERVED_15_12`: bits 12-15, mask `0xF000L`.
- `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MPLLA_SSC_CTL_OVRD_IN`
  - `MPLLA_SSC_RANGE`: bits 0-2, mask `0x0007L`.
  - `MPLLA_FRACN_CTRL`: bits 3-11, mask `0x0FF8L`.
  - `MPLLA_SSC_CLK_SEL`: bits 12-14, mask `0x7000L`.
  - `MPLLA_SSC_CTL_OVRD_EN`: bit 15, mask `0x8000L`.
- `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MPLLA_SSC_EN_OVRD_IN`
  - `MPLLA_SSC_EN_OVRD_VAL`: bit 0, mask `0x0001L`.
  - `MPLLA_SSC_EN_OVRD_EN`: bit 1, mask `0x0002L`.
  - `RESERVED_15_2`: bits 2-15, mask `0xFFFCL`.
- Start of `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MPLLB_BW_OVRD_IN`
  - This chunk includes only `MPLLB_BW_OVRD_VAL__SHIFT 0x0` and `MPLLB_BW_OVRD_EN__SHIFT 0xb`; its remaining shift and mask macros continue after the chunk boundary.

## Control Flow

There is no runtime control flow in this line range. The practical control flow is compile-time symbol resolution:

1. Driver code includes the generated register header.
2. The preprocessor exposes shift and mask constants.
3. Caller-side helper macros or inline register access code use these constants to isolate fields, insert field values, or preserve reserved bits during register writes.

The chunk itself performs no validation, sequencing, register access, or side effects.

## State Model

The modeled hardware state is a sequence of 16-bit common PHY digital registers:

- Memory-style registers expose a single full-width `DATA` field. Their state contract is simply "all 16 bits are data."
- Control and override registers split the same 16-bit register width into named fields and reserved ranges.
- `CMN_CTL` exposes a functional PHY reset bit. Misuse of this mask by callers can affect PHY reset state.
- MPLL override inputs expose enable/value pairs for bandwidth and spread-spectrum clocking controls. These constants identify the bit layout only; policy for when overrides may be asserted is outside this chunk.

The repeated `MEM_CMN*` rows imply an indexed hardware table or RAM-like register window. The header does not describe semantics for the stored `DATA` words.

## Dependencies

This chunk depends on repository-wide generated AMD register-header conventions:

- Register comments precede related `#define` symbols and act as grouping labels.
- `_SHIFT` and `_MASK` suffixes are consumed by AMDGPU register helper patterns elsewhere in the driver tree.
- Register addresses are not present in this file segment; consumers need companion `*_d.h`, `*_offset.h`, or related NBIO address headers to pair these masks with actual register offsets.
- Hardware semantic meaning comes from the NBIO 6.1 / DWC E12MP PHY register specification, not from this header alone.

There are no C includes, structs, enums, functions, or local dependencies visible inside this chunk.

## Risks

- The chunk starts mid-register: line 48877 contains only the `DATA_MASK` for `MEM_CMN3_B2_R21`; the matching comment and shift macro are immediately before the requested range. A merger must preserve that cross-boundary association.
- The chunk ends mid-register: `MPLLB_BW_OVRD_IN` has only two shift macros in this range. The remaining shift and mask macros are after line 51626.
- The repeated memory macros are mechanically uniform. Manual edits or partial regeneration could introduce off-by-one bank/row naming errors that compile cleanly but map callers to the wrong hardware row.
- Masks use `L`-suffixed constants and 16-bit field layouts. Callers should avoid assuming 32-bit field width from the C literal type; the meaningful hardware field width here is 16 bits.
- Reserved fields are explicitly named and masked in several control registers. Write paths must preserve documented reserved bits or follow the hardware programming guide; the presence of reserved masks does not mean reserved bits are safe to program arbitrarily.
- `PHY_FUNC_RST` is a reset control bit. Incorrect use may disrupt PHY operation even though this header only provides constants.

## Unresolved Cross-Chunk References

- Previous chunk: required for the complete `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MEM_CMN3_B2_R21` definition, specifically the comment and `__DATA__SHIFT` at lines 48875-48876.
- Previous chunks: required for complete coverage of earlier `MEM_CMN3_B0`, `MEM_CMN3_B1`, and the first part of `MEM_CMN3_B2`.
- Next chunk: required for the rest of `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MPLLB_BW_OVRD_IN`, beginning with `RESERVED_15_12__SHIFT` and the three masks after line 51626.
- Next chunks likely continue the MPLLB SSC override family, mirroring the MPLLA override layout visible here.
- Companion address/register-definition headers are needed to connect these shift/mask macros to numeric register offsets.
