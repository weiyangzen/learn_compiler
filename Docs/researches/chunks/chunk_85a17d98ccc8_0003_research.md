# Chunk Research: chunk_85a17d98ccc8_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`
Line range: 4862-7248

## Scope

This chunk is a generated-style AMD DPCS 4.2.0 register-offset header slice. It contains preprocessor `#define` constants only, plus the `dpcssys_cr2_rdpcstxcrind` address-block comment at lines 5496-5497. There are no C functions, structs, enums, inline helpers, or executable statements in the requested range.

The exported symbols are indirect register offsets named with the `ixDPCSSYS_*` prefix. They map DPCS CR block/lane register names to numeric offsets used by display driver code through the DPCS CR address/data aperture defined earlier in the file, such as `regDPCSSYS_CR1_DPCSSYS_CR_ADDR`, `regDPCSSYS_CR1_DPCSSYS_CR_DATA`, `regDPCSSYS_CR2_DPCSSYS_CR_ADDR`, and `regDPCSSYS_CR2_DPCSSYS_CR_DATA`.

The chunk spans the tail of the CR1 indirect-address namespace and the first part of the CR2 indirect-address namespace:

- CR1 RAWAON lane 3, RAWAON lane X, SUPX, LANEX, RAWMEM, and RAWLANEX offsets.
- CR2 SUP, lane 0-3, RAWCMN, RAWLANE0-3, RAWAONLANE0-3, RAWAONLANEX, and the beginning of SUPX offsets.

## APIs And Data Surface

The API exposed by this chunk is a large set of macro constants. Consumers include this header and use the macro value as the indirect CR offset to read or write hardware registers. The macro names encode the hardware hierarchy:

- `ixDPCSSYS_CR1_*` and `ixDPCSSYS_CR2_*` select the DPCS CR instance.
- `SUP`, `SUPX`, `LANE0` through `LANE3`, `LANEX`, `RAWCMN`, `RAWLANE*`, `RAWAONLANE*`, and `RAWMEM` select sub-blocks.
- `DIG` and `ANA` distinguish digital and analog register regions.
- The remaining suffix names the hardware register, for example power-control, override, adaptation, calibration, status, interrupt, DCC, MPLL, SSC, RTUNE, PMA/PCS transfer, or AON lane register functions.

Important families and address ranges visible in this chunk:

- Lines 4862-4942: `ixDPCSSYS_CR1_RAWAONLANE3_DIG_*`, `0x4301..0x4351`. This starts one line after `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_ATT_IDAC_OFST` at line 4861, so the lane 3 RAWAON family is incomplete inside this chunk.
- Lines 4943-5024: `ixDPCSSYS_CR1_RAWAONLANEX_DIG_*`, `0x7000..0x7051`.
- Lines 5025-5163: `ixDPCSSYS_CR1_SUPX_*`, with digital ID/clock/MPLL/SSC/override/ASIC-in registers at `0x8000..0x803c`, analog support/MPLL registers at `0x8040..0x805f`, and later digital MPLL power/RTUNE/analog override outputs at `0x8061..0x8096`.
- Lines 5164-5366: `ixDPCSSYS_CR1_LANEX_*`, including 171 digital lane registers at `0x9000..0x90c4` and 32 analog lane registers at `0x90e0..0x90ff`.
- Lines 5367-5368: `ixDPCSSYS_CR1_RAWMEM_DIG_ROM_CMN0_B0_R0` and `ixDPCSSYS_CR1_RAWMEM_DIG_RAM_CMN0_B0_R0`, at `0xa000` and `0xc000`.
- Lines 5369-5493: `ixDPCSSYS_CR1_RAWLANEX_DIG_*`, `0xe000..0xe0c8`.
- Lines 5498-5636: `ixDPCSSYS_CR2_SUP_*`, with digital support registers at `0x0000..0x003c`, analog support/MPLL registers at `0x0040..0x005f`, and additional digital MPLL/RTUNE/analog override output registers at `0x0061..0x0096`.
- Lines 5637-6212: `ixDPCSSYS_CR2_LANE0_*` through `ixDPCSSYS_CR2_LANE3_*`. Lane 1 and lane 2 have full 203-entry lane blocks (`DIG 0x1100..0x11c4` / `ANA 0x11e0..0x11ff`, and `DIG 0x1200..0x12c4` / `ANA 0x12e0..0x12ff`). Lane 0 and lane 3 expose shorter 85-entry visible blocks (`DIG 0x1000..0x10c4` plus `ANA 0x10e0..0x10ef`, and `DIG 0x1300..0x13c4` plus `ANA 0x13e0..0x13ef`).
- Lines 6213-6264: `ixDPCSSYS_CR2_RAWCMN_DIG_*`, `0x2000..0x2040`.
- Lines 6265-6764: `ixDPCSSYS_CR2_RAWLANE0_DIG_*` through `ixDPCSSYS_CR2_RAWLANE3_DIG_*`, each with 125 digital RAWLANE offsets at `0x3000..0x30c8`, `0x3100..0x31c8`, `0x3200..0x32c8`, and `0x3300..0x33c8`.
- Lines 6765-7174: `ixDPCSSYS_CR2_RAWAONLANE0_DIG_*` through `ixDPCSSYS_CR2_RAWAONLANE3_DIG_*`, plus `ixDPCSSYS_CR2_RAWAONLANEX_DIG_*`, each with 82 offsets covering AFE, RX adaptation, DFE, slicer, MPLL, signal detect, calibration, DCC, firmware, and transceiver mode controls. Address ranges are `0x4000..0x4051`, `0x4100..0x4151`, `0x4200..0x4251`, `0x4300..0x4351`, and `0x7000..0x7051`.
- Lines 7175-7248: first 74 `ixDPCSSYS_CR2_SUPX_*` offsets, ending mid-family at `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR2` (`0x804d`).

## Control Flow

There is no runtime control flow in this chunk. The C preprocessor substitutes literal numeric offsets wherever these macros are referenced. Any actual sequencing, synchronization, polling, or read-modify-write behavior lives in consumer driver code outside this header.

The implicit access pattern is still important:

1. Driver code selects the correct CR instance, such as CR1 or CR2.
2. Driver code writes an `ixDPCSSYS_*` offset to that instance's indirect address register.
3. Driver code reads or writes the associated data register.

This chunk therefore supplies the address vocabulary for hardware access but does not enforce ordering, locking, barriers, timeout policy, or field-level masking.

## State

The chunk defines no mutable software state. Its only state-like content is the static mapping from symbolic register names to hardware offsets.

The values are organized into repeated hardware windows. CR2 lane instances use predictable base ranges (`0x1000`, `0x1100`, `0x1200`, `0x1300` for logical lanes; `0x3000` through `0x3300` for RAW lanes; `0x4000` through `0x4300` for RAW AON lanes), while generic `LANEX`, `RAWLANEX`, and `SUPX` windows use high alias ranges such as `0x7000`, `0x8000`, `0x9000`, and `0xe000`. Those values are hardware ABI data and should be treated as fixed constants, not derived dynamically unless a generator or authoritative register database is used.

Several ranges contain sparse offsets. Examples include gaps between support digital and analog regions, MPLL/SSC groups, RTUNE groups, and lane TX/RX subgroups. These gaps appear intentional and should not be compacted or filled by hand.

## Dependencies

This chunk depends on the surrounding header for:

- The include guard `_dpcs_4_2_0_OFFSET_HEADER`.
- The direct MMIO aperture definitions for each DPCS CR instance.
- The address-block context comments that identify CR1 and CR2 indirect namespaces.
- Adjacent chunks that contain the beginning and continuation of split register families.

External dependencies are indirect. Consumer code in the AMD DRM display stack must include the matching ASIC register headers and use the correct register access helpers for the chip generation. The macro names here are not self-validating; correctness depends on pairing this `dpcs_4_2_0_offset.h` file with matching mask/shift headers and the corresponding DPCS 4.2.0 hardware block.

The `rg` scan outside this file mostly found matching macro names in sibling DPCS version headers, not direct uses in C code within the searched AMD GPU tree slice. That suggests these generated offset headers are versioned register databases consumed through include indirection, generated tables, or code paths outside the narrow symbol names searched.

## Risks

The main risk is hardware address integrity. A wrong numeric offset can target the wrong indirect register and cause display link, PHY, lane calibration, power sequencing, or signal-detection failures. The names include sensitive blocks such as MPLL, DCC, RX adaptation, DFE, PMA/PCS bridge, interrupt control, and analog override/status registers.

The macro families are highly repetitive. Copy/paste or generator drift can produce errors that are hard to notice in review because adjacent CR instances and lane instances often share identical suffixes with only the prefix and base offset changed.

The chunk has non-standalone family boundaries:

- The first visible define omits the `0x4300` CR1 RAWAON lane 3 entry from line 4861.
- The CR2 SUPX analog MPLLA block continues at line 7249 with `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR3`, so this chunk ends before that family is complete.

Lane symmetry is also easy to misread. Within this range, CR2 `LANE1` and `LANE2` expose larger analog suffix sets ending in `RX_RESERVED1`, while CR2 `LANE0` and `LANE3` visible analog ranges stop at `TX_RESERVED4`. That may reflect real hardware lane capabilities or adjacent chunk placement, but consumers should not infer all lane families have identical symbol counts without checking the full file.

Because these are preprocessor macros rather than typed constants, there is no compiler-level protection against using a CR1 offset with a CR2 aperture, using a raw-lane offset where a logical-lane offset is expected, or writing to a status/read-only register. The suffix names communicate intent, but enforcement must come from higher-level driver code.

## Unresolved Cross-Chunk References

- The CR1 RAWAON lane 3 family begins at line 4861, one line before this chunk, with `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_ATT_IDAC_OFST`.
- The enclosing CR1 address-block comment and earlier CR1 lane/RAWAON lane families are before this chunk.
- The CR2 address block starts in this chunk at lines 5496-5497, but direct CR2 aperture registers are defined much earlier in the file.
- The CR2 SUPX family continues after line 7248 through additional analog MPLLA/MPLLB, MPLL power, SSC, clock/reset, RTUNE, and analog override output offsets.
- Field masks, shifts, reset values, and access permissions are not present in this offset header slice and must be resolved from companion generated headers or hardware documentation.
- Actual read/write call sites, locking, polling, and sequencing rules are outside this chunk.
