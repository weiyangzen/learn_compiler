# Chunk Research: chunk_df4c7835df74_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`
Line range: 2475-4861

## Overview

This chunk is a generated AMDGPU Display Core register-offset header fragment for DPCS 4.2.0. It contains preprocessor constants only: `#define` names mapped to hexadecimal register or indirect-register offsets. There are no functions, structs, enums, executable statements, or conditional preprocessor branches in the visible range.

The range starts inside the `DPCSSYS_CR0_RAWAONLANE0` indirect register set and continues through the rest of the `dpcssys_cr0_rdpcstxcrind` block, the `dpcssys_cr1_rdpcstxcrind` block header, and most of the early CR1 lane/register families. It ends at the first macro of `DPCSSYS_CR1_RAWAONLANE3`, so both ends of the chunk are split across neighboring chunks.

## APIs

The exported interface is a large set of C preprocessor macros consumed by AMD display driver register-list code. Macro names use the generated `ixDPCSSYS_*` form and expand to numeric offsets, for example:

- `ixDPCSSYS_CR0_RAWAONLANE0_DIG_RX_PHSADJ_MAP` at line 2475 expands to `0x400a`.
- `ixDPCSSYS_CR0_SUPX_DIG_IDCODE_LO` at line 2875 expands to `0x8000`.
- `ixDPCSSYS_CR1_SUP_DIG_IDCODE_LO` at line 3348 expands to `0x0000`.
- `ixDPCSSYS_CR1_RAWAONLANE2_DIG_TX_DCC_CONFIG` at line 4860 expands to `0x4251`.
- `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_ATT_IDAC_OFST` at line 4861 expands to `0x4300`.

Visible macro families and ranges:

- `CR0_RAWAONLANE0`: lines 2475-2546, 72 visible macros, offsets `0x400a`-`0x4051`; this is a suffix of the full lane-0 always-on raw lane set.
- `CR0_RAWAONLANE1`, `CR0_RAWAONLANE2`, `CR0_RAWAONLANE3`: lines 2547-2792, each 82 macros, offsets `0x4100`-`0x4351`.
- `CR0_RAWAONLANEX`: lines 2793-2874, 82 macros, offsets `0x7000`-`0x7051`; this is the indexed/generic always-on lane view.
- `CR0_SUPX`: lines 2875-3013, 139 macros, offsets `0x8000`-`0x8096`; this covers common/supervisor digital and analog PHY controls.
- `CR0_LANEX`: lines 3014-3216, 203 macros, offsets `0x9000`-`0x90ff`; this covers generic lane digital PCS, FSM, IRQ, PMA, TX/RX control, and memory/register windows.
- `CR0_RAWMEM`: lines 3217-3218, 2 macros, offsets `0xa000` and `0xc000`; these expose raw memory slices.
- `CR0_RAWLANEX`: lines 3219-3343, 125 macros, offsets `0xe000`-`0xe0c8`; this is another raw generic lane view with PCS, FSM, IRQ, PMA, and TX/RX controls.
- `CR1_SUP`: lines 3348-3486, 139 macros, offsets `0x0000`-`0x0096`, after the `// addressBlock: dpcssys_cr1_rdpcstxcrind` comment.
- `CR1_LANE0` and `CR1_LANE3`: lines 3487-3571 and 3978-4062, each 85 macros, offsets `0x1000`-`0x10ef` and `0x1300`-`0x13ef`.
- `CR1_LANE1` and `CR1_LANE2`: lines 3572-3977, each 203 macros, offsets `0x1100`-`0x12ff`.
- `CR1_RAWCMN`: lines 4063-4114, 52 macros, offsets `0x2000`-`0x2040`.
- `CR1_RAWLANE0` through `CR1_RAWLANE3`: lines 4115-4614, each 125 macros, offsets `0x3000`-`0x33c8`.
- `CR1_RAWAONLANE0` through `CR1_RAWAONLANE2`: lines 4615-4860, each 82 macros, offsets `0x4000`-`0x4251`.
- `CR1_RAWAONLANE3`: line 4861 only in this chunk, offset `0x4300`; the rest of the family is in the next chunk.

The chunk does not define `_BASE_IDX` macros for these `ix*` constants. Those base-indexed MMIO macros appear elsewhere in the same header for `reg*` definitions, while the `ix*` names here are indirect-address values.

## Control Flow

There is no runtime control flow. The only ordering is textual declaration order, which mirrors hardware register-map layout:

1. The chunk resumes a sequential CR0 always-on lane table at offset `0x400a`.
2. It emits repeated per-lane register families whose offsets advance by lane-sized strides, typically `0x100` between lane instances.
3. It transitions from CR0 generic/supervisor/raw lane definitions to a new CR1 address block at lines 3346-3347.
4. It emits CR1 supervisor, lane, raw-common, raw-lane, and always-on raw-lane definitions.
5. It stops after the first CR1 lane-3 always-on definition.

Any executable behavior is in consumers that use these macros to populate register tables or issue indirect register accesses. This fragment itself only supplies compile-time constants.

## State

The state represented here is hardware-addressing metadata, not C storage. Each macro binds one symbolic register name to an integer offset used by the display driver.

Important state characteristics:

- Offsets are local to DPCS indirect address spaces, not ordinary memory variables.
- `CR0_*` and `CR1_*` prefixes distinguish DPCS transmitter/controller instances or address blocks.
- `LANE0`-`LANE3` name families expose per-lane register aliases.
- `LANEX` and `RAW*X` name families expose generic/indexed lane views used when code addresses a selected lane rather than a fixed numbered lane.
- `SUP`/`SUPX` and `RAWCMN` families expose common PHY state such as ID code, reference clocks, MPLL A/B controls, spread-spectrum fields, bandgap/RTUNE/RCAL controls, power sequencing, calibration, and analog monitor/override fields.
- Lane families include link/PHY state categories visible from macro names: PCS controls, adaptive equalization, decision feedback equalizer data, slicer controls, signal detect calibration, transmit DCC controls, FSM fast-path status/control, IRQ status/clear/mask registers, PMA override inputs/outputs, TX control, RX control, and OCLA/debug hooks.
- Some offset ranges are sparse. For example `CR0_SUPX` has gaps around the digital/analog boundary, and `CR0_LANEX` reaches `0x90ff` with gaps between functional sub-blocks. Consumers must use the defined constants rather than assuming every numeric offset is valid.

## Dependencies

This chunk depends on the rest of `dpcs_4_2_0_offset.h` for its include guard, license header, earlier CR0 definitions, later CR1/CR2/CR3/CR4 definitions, and related top-level MMIO address/data register constants. Lines 2475-4861 are not a standalone header.

The companion bitfield header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h` supplies shift and mask macros for the same DPCS 4.2.0 register map. Offset macros here identify registers; field macros in the companion header identify bit positions and masks inside those registers.

In this tree, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both `dpcs/dpcs_4_2_0_offset.h` and `dpcs/dpcs_4_2_0_sh_mask.h`. That resource file builds link-encoder and HPO DP link-encoder register tables through macros such as `DPCS_DCN31_REG_LIST(id)` and `DCN3_1_RDPCSTX_REG_LIST(id)`, defined in `dcn31_dio_link_encoder.h` and `dcn31_hpo_dp_link_encoder.h`.

Nearby sibling generated maps, including `dpcs_4_2_2_offset.h`, `dpcs_4_2_3_offset.h`, and `dpcs_3_1_4_offset.h`, contain equivalent macro names and offsets for related ASIC register versions. Those files are useful for comparison but are not directly included by this chunk.

## Risks

- A single wrong hexadecimal value can direct low-level display code to the wrong PHY register. Because these constants represent hardware-facing offsets, mistakes can cause link-training, signal-detect, calibration, interrupt, or power-state failures that are hard to diagnose from C control flow alone.
- The repeated lane patterns invite copy/paste or generator drift. Many names differ only by `CR0`/`CR1`, `LANE0`/`LANE1`, or `RAW`/`RAWAON`; accidental prefix substitution would still compile.
- Offset reuse is intentional across separate address spaces. For example CR0 and CR1 always-on lane families both use offsets such as `0x4000`-`0x4251`; treating offsets as globally unique would be incorrect.
- The chunk boundary hides the first ten `CR0_RAWAONLANE0` definitions before line 2475 and hides the rest of `CR1_RAWAONLANE3` after line 4861. Any count or completeness check limited to this chunk will falsely report incomplete lane tables.
- Consumers must pair these offset macros with the correct indirect-address/data access path and companion masks. Using a register name with the wrong DPCS block, wrong lane table, or wrong mask header can compile but address the wrong hardware field.
- Generated headers are usually synchronized with ASIC register databases. Manual edits risk diverging from the authoritative hardware description and from sibling offset/mask files.

## Unresolved Cross-Chunk References

- Lines 2465-2474, outside this chunk, contain the start of `CR0_RAWAONLANE0` (`0x4000`-`0x4009`). This chunk begins at `RX_PHSADJ_MAP`, so the complete lane-0 always-on register sequence requires the previous chunk.
- Lines after 4861 contain the remainder of `CR1_RAWAONLANE3`, starting with `AFE_CTLE_IDAC_OFST` at `0x4301`. This chunk only includes its first macro.
- The earlier part of the header defines the include guard and the MMIO `regDPCSSYS_CR*_DPCSSYS_CR_ADDR/DATA` access registers that likely frame how these `ix*` indirect offsets are reached.
- Later chunks likely continue the same generated pattern for `CR1_RAWAONLANE3`, `CR1_RAWAONLANEX`, additional CR1 common/raw blocks, and later DPCS instances (`CR2`, `CR3`, `CR4`).
- Field-level interpretation is unresolved in this chunk; it requires matching symbols in `dpcs_4_2_0_sh_mask.h`.
