# Chunk Research: chunk_8d96dd2c8efb_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 57220-59666

## Scope

This chunk is a generated AMDGPU DPCS ASIC register field header fragment. It contains C preprocessor `#define` constants for bit shifts and bit masks, not executable functions, structs, or runtime state. The visible register fields describe `DPCSSYS_CR2_RAWAONLANE*` digital/raw always-on lane registers for lane0 tail fields, complete lane1 through lane3 field maps, and the beginning of laneX aggregate field maps.

## APIs and Exports

The public surface in this chunk is macro-only. Each register block is introduced by a `//DPCSSYS_CR2_RAWAONLANE...` comment and then exports field macros using the pattern:

- `<REGISTER>__<FIELD>__SHIFT` for the field bit offset.
- `<REGISTER>__<FIELD>_MASK` for the field bit mask.

The chunk exposes register field definitions for these major categories:

- Lane0 continuation from `DPCSSYS_CR2_RAWAONLANE0_DIG_FAST_FLAGS` through `DPCSSYS_CR2_RAWAONLANE0_DIG_TX_DCC_CONFIG`.
- Full lane1 and lane2 maps from `AFE_ATT_IDAC_OFST` through `TX_DCC_CONFIG`.
- Full lane3 map from `AFE_ATT_IDAC_OFST` through `TX_DCC_CONFIG`.
- LaneX aggregate/alias map from `AFE_ATT_IDAC_OFST` through the start of `SIGDET_OUT_IN`.

The exported fields cover RX adaptation and calibration values (`RX_ADPT_*`, `RX_ADAPT_DONE`, `RX_ADAPT_FOM`), DFE and slicer controls, fast calibration flags, TX/RX override controls, loss-of-signal and signal-detect filtering, PLL status and disable controls, firmware configuration words, transceiver mode inputs, DCC calibration codes, TX DCC bank access, and MPLL background control.

## Control Flow

There is no runtime control flow in this chunk. Inclusion by C sources makes these constants available to register access helpers elsewhere in the AMDGPU driver. Runtime behavior is controlled by the consumers that combine these masks and shifts with MMIO register addresses from companion ASIC register headers.

The generation pattern is sequential and regular:

1. Define field offsets for one register.
2. Define the matching masks for the same register.
3. Move to the next register comment block.
4. Repeat the same field schema for lane-specific prefixes `RAWAONLANE1`, `RAWAONLANE2`, `RAWAONLANE3`, and the aggregate `RAWAONLANEX`.

Lane0 is not complete in this chunk: the line range begins in the middle of `DPCSSYS_CR2_RAWAONLANE0_DIG_FAST_FLAGS`, with the first visible lines continuing shift definitions from an earlier chunk. LaneX is also not complete here: the line range ends before the reserved mask for `DPCSSYS_CR2_RAWAONLANEX_DIG_SIGDET_OUT_IN` and before the laneX firmware/mode/config tail blocks that are expected by comparison with lanes 0-3.

## State and Data Semantics

The macros model 16-bit hardware register fields. Most masks are within `0x0000FFFFL`, and reserved fields cover unused high bits in each 16-bit register. Common field widths visible in this chunk include:

- 1-bit flags for enable/done/status/override selectors, such as `PH2_PWRUP_DONE`, `RX_ADAPT_DONE`, `FAST_*`, `*_OVRD_EN`, and `MPLL_STATE_DLY_EN`.
- 2-bit or 3-bit mode/response/threshold fields, such as lane transceiver mode and signal detect thresholds.
- 5-bit to 13-bit calibration/adaptation values, such as phase adjustment, CTLE/DFE taps, DCC calibration codes, and VGA/CTLE values.
- Full 16-bit opaque firmware/config/data fields, such as `DIG_FW_MM_CONFIG`, `DIG_FW_CALIB_CONFIG`, `DIG_TX_DCC_CONFIG`, `DIG_TX_DCC_BANK_ADDR`, and `DIG_TX_DCC_BANK_DATA`.

The state represented is hardware state, not software-owned memory. Correct use depends on matching each mask/shift pair with the corresponding register address and respecting reserved bits when composing writes.

## Dependencies

This header fragment depends on the broader generated AMD ASIC register include set:

- Register address macros for the same DPCS 4.2.2 block are expected in sibling headers, while this file supplies only shift/mask definitions.
- Consumers likely use AMDGPU register macros/helpers that apply `FIELD_PREP`-style operations or manual `(value << SHIFT) & MASK` composition.
- The field names imply hardware/firmware dependencies on DPCS lane initialization, RX adaptation, DFE calibration, signal detect, DCC calibration, MPLL control, and lane transceiver mode programming.

There are no local includes, function calls, type references, or compile-time conditionals visible in this chunk.

## Risks and Invariants

- The header is generated-looking and highly repetitive; manual edits risk creating subtle mismatches between lane0/lane1/lane2/lane3/laneX definitions.
- Consumers must not infer register width beyond the masks here. The constants describe 16-bit field layouts even though C integer literals are used.
- Reserved masks are exported like normal fields. Write paths should preserve or explicitly handle reserved bits according to hardware programming rules.
- LaneX appears to mirror per-lane fields as a generic or broadcast alias. Confusing laneX with a physical lane-specific prefix could route writes to the wrong address if paired with the wrong register-address macro.
- Some field names use generic `data`, `ADDR`, or `DATA`, so semantic meaning is only recoverable from the register block name and external hardware documentation.
- The chunk starts and ends inside register groups, so validation of field completeness requires adjacent chunks.

## Unresolved Cross-Chunk References

- Lines before 57220 contain the beginning of `DPCSSYS_CR2_RAWAONLANE0_DIG_FAST_FLAGS`; this chunk only sees the tail of its shift macros and all visible masks.
- Earlier lane0 register blocks before `DIG_FAST_FLAGS` are outside this chunk, including the start of lane0 adaptation and calibration definitions that lanes 1-3 show completely here.
- Lines after 59666 should contain the remaining `DPCSSYS_CR2_RAWAONLANEX_DIG_SIGDET_OUT_IN` reserved mask and likely the laneX firmware, transceiver mode, RX signal-detect config, and TX DCC config fields, based on the complete lane0-lane3 pattern.
- The matching register address definitions and all runtime users are outside this chunk; this report cannot confirm which fields are read-only, write-only, sticky, or firmware-owned.
