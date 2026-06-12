# Chunk Research: chunk_d594692023e6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`
Line range: 2407-4793

## Scope

This chunk is a middle slice of the generated AMD DPCS 3.1.4 register-offset header. It contains preprocessor constants for DPCSSYS CR1 and CR2 register offsets used by DCN 3.1.4 display PHY code.

The range is data-only C preprocessor content. It defines no functions, structs, enums, inline helpers, storage objects, or executable statements. The visible API surface is 2,383 `#define` constants whose names encode DPCS register blocks and whose values encode indirect register offsets.

The chunk starts inside the CR1 lane 1 register list at `ixDPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CNT_0` and ends inside the CR2 lane 3 receive-statistics list at `ixDPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CNT_2`.

## APIs And Data Defined

- Macro pattern: `ixDPCSSYS_<CR instance>_<lane/common/sup block>_<DIG/ANA>_<register_name>`.
- Macro values are integer register offsets, formatted as 16-bit hex constants such as `0x1187`, `0x2000`, `0x9000`, and `0xe0c8`.
- CR1 content accounts for 1,753 visible macros. It covers the tail of `CR1_LANE1`, full or large lane groups for `CR1_LANE2`, `CR1_LANE3`, `CR1_LANEX`, raw common and raw lane blocks, always-on raw lane blocks, and the `CR1_SUPX` supervisor-like alias block.
- CR2 content accounts for 630 visible macros. It begins at the `dpcssys_cr2_rdpcstxcrind` address block and covers `CR2_SUP`, `CR2_LANE0`, `CR2_LANE1`, `CR2_LANE2`, and the opening part of `CR2_LANE3`.
- Lane digital offset families include ASIC override/input/output registers, TX power-control state and timing registers, DCC DAC/bank controls, TX clock alignment, LBERT controls, RX power/VCO calibration/CDR/DPLL/adaptation/statistics groups, MPHY RX controls, and digital-to-analog override/status registers.
- Lane analog offset families include TX override measurement, TX power override, alternate bus, ATB measurement, DCC DAC/control, termination code/control, TX override clock, TX misc/reserved registers, and for full RX-capable lanes, RX clock/CDR/slicer/power/squelch/calibration/ATB measurement registers.
- CR1 raw common offsets cover common control, MPLLA/MPLLB override and SSC control, lane FSM extension, MPLL state, TX calibration, SRAM init, OCLA, common AON RTUNE values for lanes 0-7, common SRAM/power/supervisor/resistance/reference/misc controls, and firmware/PCS ID-code registers.
- CR1 raw lane offsets cover per-lane PCS transfer interfaces (`PCS_XF_*`), RX adaptation handshakes and FOM, TX pre/main/post direction registers, lane numbering, ATE override, RX EQ override, FSM override/status/calibration/adaptation controls, lane reset/protocol controls, power controls, LBERT/BIST/PRBS/debug/status registers, and late ATE override extensions.
- CR1 raw always-on lane offsets cover AFE/CTLE/DFE offsets, RX IQ/phase/slicer/adaptation status, MPLL tune and disable state, common calibration status, LOS/signal-detect controls, RX override outputs, RX DCC calibration codes, TX DCC bank/control/status, and related lane statistics.
- `LANEX`, `RAWLANEX`, `RAWAONLANEX`, and `SUPX` groups are aggregate or indexed aliases with distinct offset ranges (`0x9000`, `0xe000`, `0x7000`, and `0x8000` respectively), not duplicates of the numbered lane symbols.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated textual ordering by address block and offset.

The typical consuming flow is indirect:

1. DCN 3.1.4 resource code includes this offset header and the companion DPCS shift/mask header.
2. Register access tables or token-pasting MMIO helper macros refer to `ixDPCSSYS_*` names for the register address portion of a hardware access.
3. The matching `DPCSSYS_*__FIELD__SHIFT` and `_MASK` constants from `dpcs_3_1_4_sh_mask.h` provide bitfield layout for the same register names.
4. Caller code performs the actual read, write, poll, or read-modify-write operation through AMD display register helpers; this header only supplies compile-time offsets.

Because of that structure, this chunk influences behavior only by binding symbolic register names to the intended DPCS indirect offsets. A wrong constant can redirect otherwise-correct MMIO helper code to a different lane, common block, or analog/PHY control register.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware I/O.
- Its constants describe hardware state addressability for DPCS CR1 and CR2 PHY blocks.
- CR1 lane state represented here includes lane 1 RX statistics/analog tail registers, full lane 2 TX/RX control and adaptation state, lane 3 TX-oriented and RX-stat subset state, lane alias `LANEX`, raw lane PCS/FSM/debug state, raw always-on analog/adaptation state, and supervisor/MPLL/RTUNE state.
- CR2 state represented here includes supervisor/MPLL/RTUNE state plus lane 0, lane 1, lane 2, and partial lane 3 register offsets. Lane 0 and lane 3 expose reduced TX and RX-stat/TX-analog subsets in this chunk, while lanes 1 and 2 expose fuller TX/RX power, calibration, adaptation, statistics, and analog RX/TX sets.
- Repeated offset patterns are intentional. Numbered lanes generally advance by `0x100` within an instance, while CR1 aggregate aliases use higher ranges such as `0x7000`, `0x8000`, `0x9000`, and `0xe000`.
- The same numeric offsets appear under CR1 and CR2 because each CR instance is a separate address block. The prefix is part of the API contract and cannot be ignored.

## Dependencies

- Direct known local includer: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, which includes both `dpcs/dpcs_3_1_4_offset.h` and `dpcs/dpcs_3_1_4_sh_mask.h`.
- Required companion header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`, which defines the field shifts and masks for the register names whose offsets are listed here.
- This file is protected by the `_dpcs_3_1_4_OFFSET_HEADER` include guard declared near the file prologue outside this chunk.
- Runtime users depend on AMD display register access helpers and DCN 3.1.4 resource tables outside this chunk. Those helpers are expected to combine generated offset symbols with generated shift/mask symbols.
- The authoritative source for these values is external generated ASIC register data. This header should be treated as generated hardware contract data, not hand-authored logic.

## Risks And Invariants

- Offset fidelity is the main invariant. A single wrong hex value can point reads or writes at the wrong PHY lane, wrong CR instance, or wrong analog/common register.
- Prefix fidelity is also critical. `CR1_*` and `CR2_*` symbols can share the same numeric offset while targeting separate address blocks.
- Lane numbering and alias groups must remain distinct. `LANE2`, `LANEX`, `RAWLANE2`, `RAWLANEX`, `RAWAONLANE2`, and `RAWAONLANEX` are separate hardware views even when their register-name suffixes are similar.
- Some lane groups are visibly asymmetric. For example, CR2 lane 0 and lane 3 expose fewer RX-related offsets than CR2 lanes 1 and 2 in this range. Consumers should not infer that every lane has the full lane 1 or lane 2 register surface.
- Gaps in numeric ranges are meaningful generated omissions, not missing C syntax. Examples include jumps from TX controls to RX statistics or analog blocks where registers are absent for a lane variant.
- Manual edits are high risk because downstream code usually refers to these names through macro expansion. Renaming, reordering, or changing a value can break compilation or silently alter hardware access.

## Unresolved Cross-Chunk References

- Lines before 2407 contain the start of the `CR1_LANE1` register family, including the earlier RX adaptation and RX statistics offsets leading up to `0x1186`.
- The CR1 address-block comment and file prologue are outside this chunk, so the complete CR1 block declaration must be read from earlier lines.
- Lines after 4793 continue `CR2_LANE3_DIG_RX_STAT_*` with `STAT_CNT_3` through `STAT_STOP`, then CR2 lane 3 analog TX offsets and later CR2 raw common/lane families.
- The requested slice includes the transition into `dpcssys_cr2_rdpcstxcrind`, but not the end of the CR2 address block or the file closing include guard.
- Exact runtime programming sequences for these DPCS offsets are outside this chunk. This report identifies the visible compile-time API and likely MMIO dependency path, but not every caller-side register operation.
