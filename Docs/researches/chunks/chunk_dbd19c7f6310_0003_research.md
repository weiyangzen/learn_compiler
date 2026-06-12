# Chunk Research: chunk_dbd19c7f6310_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`
Line range: 4873-7259

## Scope

This chunk is a generated AMD DPCS 4.2.3 register offset header slice. It contains preprocessor constants only: no functions, structs, enums, storage, conditionals, or executable statements.

The range contains 2,383 `#define` entries. All visible symbols are indirect DPCS register offsets using the `ixDPCSSYS_*` naming convention. The chunk begins in the tail of the CR1 raw always-on lane 2 table and ends mid-way through the CR2 `SUPX` supervisor-extension table.

## API Surface

The exported API is macro-only. Each macro maps a generated symbolic register name to a hexadecimal indirect-register offset. Consumers include this header for the DPCS 4.2.3 ASIC register map and pair these offsets with field definitions from `dpcs_4_2_3_sh_mask.h`.

Visible macro groups:

- `ixDPCSSYS_CR1_RAWAONLANE2_*`: tail of raw always-on lane 2 digital calibration, TX DCC, MPLL, signal-detect, firmware, transceiver-mode, and RX/TX DCC configuration offsets.
- `ixDPCSSYS_CR1_RAWAONLANE3_*` and `ixDPCSSYS_CR1_RAWAONLANEX_*`: complete raw always-on lane 3 and generic lane-X tables for AFE/DFE calibration, RX adaptation, slicer controls, common calibration status, override/status, signal detect, firmware configuration, and DCC controls.
- `ixDPCSSYS_CR1_SUPX_*`: CR1 generic supervisor-extension offsets for ID code, reference clock and MPLLA/MPLLB overrides, spread-spectrum controls, ASIC input views, analog prescaler/RTUNE/bandgap/MPLL controls, MPLL power-control status, clock/reset timing, RTUNE state, TX calibration, and analog override/status outputs.
- `ixDPCSSYS_CR1_LANEX_*`: CR1 generic lane-X digital and analog lane offsets, including ASIC lane/TX/RX override inputs and outputs, TX power states and power-up timing, DCC DAC controls, TX clock alignment, LBERT, RX statistics, RX margining, TX analog controls, and RX analog controls.
- `ixDPCSSYS_CR1_RAWLANEX_*`: CR1 raw lane-X PCS/XF offsets for TX/RX override, PCS input/output, TX control words, RX adaptation requests/acks, training sequence status, PCS lane routing, PHY power state, and ATE override/status registers.
- `ixDPCSSYS_CR2_SUP_*`: start of the CR2 supervisor table under `dpcssys_cr2_rdpcstxcrind`, with the same supervisor pattern as CR1 `SUPX` but using the non-extended CR2 offsets beginning at `0x0000`.
- `ixDPCSSYS_CR2_LANE0_*` through `ixDPCSSYS_CR2_LANE3_*`: per-lane CR2 digital/analog lane offsets. Lane 1 and lane 2 expose full TX and RX analog tables in this chunk; lane 0 and lane 3 expose the shorter visible TX-side lane tables before the next lane/group begins.
- `ixDPCSSYS_CR2_RAWCMN_*`: CR2 raw common offsets for common control, MPLLA/MPLLB overrides, lane FSM extension, TX calibration code, SRAM init state, OCLA, supervisor analog override, PCS/FW IDs, AON common RTUNE values, SRAM block config, power-gating override, supervisor override, VREF stats, resistor override, reference range, and miscellaneous common config.
- `ixDPCSSYS_CR2_RAWLANE0_*` through `ixDPCSSYS_CR2_RAWLANE3_*`: CR2 raw per-lane PCS/XF offset tables.
- `ixDPCSSYS_CR2_RAWAONLANE0_*` through `ixDPCSSYS_CR2_RAWAONLANE3_*` and `ixDPCSSYS_CR2_RAWAONLANEX_*`: CR2 raw always-on per-lane and generic lane-X tables mirroring the AFE/DFE/RX-adaptation/DCC pattern.
- `ixDPCSSYS_CR2_SUPX_*`: beginning of CR2 supervisor-extension offsets, visible from `IDCODE_LO` through `BANDGAP_ASIC_IN`.

No duplicate macro names were visible within the requested line range.

## Register Groups And State

Lines 4873-4891 finish `CR1_RAWAONLANE2` at offsets `0x423f`-`0x4251`. This is a boundary tail: the earlier AFE, DFE, RX adaptation, and first DCC calibration entries for lane 2 are before the requested range.

Lines 4892-5055 define complete CR1 raw always-on lane 3 and generic lane-X blocks. The lane 3 table uses offsets `0x4300`-`0x4351`; the generic lane-X table uses `0x7000`-`0x7051`. The two blocks have the same register-name suffixes, allowing code or generated tables to address either a concrete lane or a parameterized lane alias.

Lines 5056-5522 define CR1 supervisor-extension, generic lane-X, and raw lane-X blocks. `CR1_SUPX` runs from `0x8000` through `0x8096`; `CR1_LANEX` runs from `0x9000` through `0x90ff`; `CR1_RAWLANEX` runs from `0xe000` through `0xe0c8`. These macros describe addressable hardware state for PLL control/status, analog calibration, lane override/status, TX/RX lane programming, PCS/XF control, and test/ATE surfaces.

Lines 5525-5526 introduce the visible address block comment `dpcssys_cr2_rdpcstxcrind` with base address `0x0`. Lines 5527-5665 then define `CR2_SUP` offsets `0x0000`-`0x0096`, the non-extended CR2 supervisor register map.

Lines 5666-6241 define CR2 lane offsets. `CR2_LANE0` uses `0x1000`-`0x1054`, `CR2_LANE1` uses `0x1100`-`0x11ff`, `CR2_LANE2` uses `0x1200`-`0x12ff`, and `CR2_LANE3` uses `0x1300`-`0x1354`. The lane tables cover digital ASIC override views, TX power state/timing, DCC DAC control, TX alignment/test, RX status/margining, TX analog controls, and for lanes 1-2, RX analog controls.

Lines 6242-6793 define CR2 raw common and raw lane tables. `CR2_RAWCMN` spans `0x2000`-`0x2040`, while `CR2_RAWLANE0` through `CR2_RAWLANE3` span `0x3000`-`0x30c8`, `0x3100`-`0x31c8`, `0x3200`-`0x32c8`, and `0x3300`-`0x33c8`. These offsets expose common PLL/RTUNE/AON state and per-lane PCS/XF state.

Lines 6794-7203 define CR2 raw always-on lane tables for lanes 0-3 and generic lane-X. Concrete lanes use `0x4000`-`0x4051`, `0x4100`-`0x4151`, `0x4200`-`0x4251`, and `0x4300`-`0x4351`; generic lane-X uses `0x7000`-`0x7051`. The suffix sequence mirrors the CR1 raw always-on lane pattern.

Lines 7204-7259 begin `CR2_SUPX` offsets `0x8000`-`0x8038`, covering ID code, clock/PLL overrides, spread-spectrum controls, ASIC input views, and bandgap ASIC input. The rest of the `CR2_SUPX` analog and status table continues after this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish an already-open CR1 lane table.
2. Emit complete CR1 lane, supervisor-extension, generic lane, and raw lane alias tables.
3. Start the CR2 indirect-register address block.
4. Emit CR2 supervisor, lane, raw common, raw lane, raw always-on lane, and generic lane-X offset tables.
5. Begin the CR2 supervisor-extension table.

Runtime behavior is entirely in consumers that include this header and pass these offsets to AMDGPU display register access helpers.

## Dependencies

Direct include usage found in this repository: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes both `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`, selecting this DPCS register map for the DCN 3.1.6 resource path.

Other dependencies and invariants:

- Field layouts are external to this chunk and live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`.
- The header prologue, include guard, and earlier display-decoder register definitions are outside this slice.
- Hardware semantics come from AMD DPCS register definitions. This file gives offsets but not field widths, legal values, reset values, access permissions, side effects, or required programming sequences.
- Macro naming follows generated ASIC conventions. Similar symbols exist in neighboring version headers such as `dpcs_4_2_0_offset.h` and `dpcs_4_2_2_offset.h`; consumers must include the ASIC-matched version.

## Risks And Invariants

- Boundary risk: the first visible line is the middle of `CR1_RAWAONLANE2`, so this chunk does not contain the full lane 2 offset table.
- Boundary risk: the last visible line stops at `ixDPCSSYS_CR2_SUPX_DIG_BANDGAP_ASIC_IN`; immediately following lines continue the same `CR2_SUPX` table with charge-pump ASIC inputs and analog controls.
- Generated-header drift risk: these constants must stay synchronized with `dpcs_4_2_3_sh_mask.h` and the underlying hardware register database. A wrong offset compiles cleanly but can target the wrong indirect register.
- Alias risk: concrete lane tables and `LANEX`/`RAWLANEX`/`RAWAONLANEX` generic tables share many suffixes but different offset bases. Mixing a concrete-lane offset with a generic-lane access path can silently program the wrong target.
- Repetition risk: CR1 and CR2 blocks repeat near-identical suffix sequences with different prefixes and base offsets. Copy/paste or generator mistakes are hard to spot by name alone.
- Access-semantics risk: names include override, status, calibration, firmware, ATE, and reserved registers, but this offset header does not say which are read-only, write-only, self-clearing, timing-sensitive, or reserved for hardware/firmware.
- Width/type risk: all values are untyped preprocessor integer constants. Callers rely on external register helpers to interpret them as indirect-register offsets, not direct MMIO addresses.

## Unresolved Cross-Chunk References

- Previous chunk: the start and most of `CR1_RAWAONLANE2` precede line 4873, including its AFE/DFE/RX-adaptation and early calibration offsets.
- Previous file context: CR1 address-block comments and earlier CR1 concrete lane/common/supervisor tables are outside this range.
- Next chunk: `CR2_SUPX` continues after line 7259 with charge-pump ASIC inputs, analog prescaler/RTUNE/bandgap/MPLL controls, MPLL power-control state, clock/reset timing, RTUNE status, TX calibration, and analog override/status outputs.
- Whole-file context: the final include-guard close and any later CR2/CR3/other DPCS tables are outside this slice.
- Integration context: this chunk cannot identify which driver paths actually read or write each offset, nor the sequencing, polling, lock ordering, or firmware coordination required for these registers.
