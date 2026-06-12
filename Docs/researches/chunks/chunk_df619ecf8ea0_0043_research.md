# Chunk Research: chunk_df619ecf8ea0_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 102398-104951

## Scope

This chunk is a middle slice of the generated AMD DPCS 4.2.3 shift/mask header. The visible range is preprocessor-only register field metadata: it defines `__SHIFT` constants for DPCS PHY CR0 lane register bitfields. It contains no functions, structs, enums, executable statements, address offsets, or mask values.

The range starts inside the `C20_PHY_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2` field list, continues through the rest of Lane1 RX power/VCO/CDR/adaptation/stat/IQC/analog RX field shifts, then covers a large Lane2 surface: ASIC TX override/input/output fields, TX power/DCC/stat/clock-align/LBERT/FIFO/analog TX fields, ASIC RX override/input/output fields, RX power/VCO/CDR/adaptation/stat/IQC/analog RX fields. The chunk ends inside the opening Lane3 ASIC TX input group at `C20_PHY_CR0_LANE3_DIG_ASIC_TX_ASIC_IN_0__DATA_EN__SHIFT`.

Within this requested window there are 2,121 `#define` lines across 434 commented register groups. All visible definitions are `__SHIFT` constants; no `__MASK` constants appear in this chunk.

## APIs And Data Defined

- The public API surface is generated C preprocessor constants named like `C20_PHY_CR0_LANE<n>_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`.
- Each constant gives the least-significant bit position for one hardware register field, generally within a 16-bit DPCS PHY register. Values are small hexadecimal bit indexes such as `0x0`, `0x5`, `0xa`, and `0xf`.
- Lane1 visible definitions are RX-oriented and include power-state timing/control/status, RX VCO calibration controls/status, LBERT receive test controls, CDR/DPLL controls, adaptation configuration/status, slicer/DFE/DCC offsets, statistic counters/match controls, IQC controls, and analog RX override/calibration/status/control-register fields.
- Lane2 definitions cover both transmit and receive sides. TX-side groups include ASIC lane/TX overrides, TX ASIC inputs/outputs, TX power states and power-up timing, TX DCC offsets/status, TX statistic counters, TX clock alignment, TX LBERT pattern/test fields, TX level/FIFO controls, and analog TX override/DCC/equalization/status/CREG fields.
- Lane2 RX-side groups include ASIC RX overrides and ASIC inputs for reset/invert/data enable/request/low-power/pstate/rate/width/sigdet/VCO/equalization/DFE fields, RX power-state and timing controls, VCO/CDR/DPLL controls, adaptation and SSM controls, statistics, IQC, analog RX override/calibration/loopback/slicer/AFE/CREG fields.
- The chunk opens Lane3 with the same ASIC TX override and ASIC input shape seen for Lane2, but only through the first few `TX_ASIC_IN_0` fields before the requested range ends.
- Consumers are expected to pair these shift constants with matching mask constants and register offsets from generated AMD ASIC register headers. This chunk supplies field positions only, not register addresses or access helpers.

## Control Flow

There is no runtime control flow in this chunk. The macros affect code indirectly when included by AMD display/DPCS code and used in register-update macros.

The typical consuming flow is:

1. A DPCS/DCN source file includes `dpcs_4_2_3_sh_mask.h`; in this tree `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes it directly.
2. Register-table or field-update macros refer to generated names for a specific lane, register, and field.
3. The `__SHIFT` value is combined with a matching mask to pack a field value before MMIO writes or to unpack a field after MMIO reads.
4. Hardware state changes then occur through the consuming register access helpers, not through this header itself.

Because these constants are compile-time metadata, a bad shift does not create direct C control-flow changes. It instead routes bits to the wrong hardware field, which can alter PHY lane power sequencing, TX/RX overrides, calibration, test, equalization, or status interpretation.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes.
- Its constants describe hardware state layout for DPCS PHY CR0 lane registers.
- Consumer writes using these shifts can affect lane loopback, transceiver mode, TX/RX reset and data-enable controls, low-power/pstate/rate/width signaling, TX cursor/equalization/DCC settings, RX VCO/CDR/DPLL behavior, adaptation thresholds and coefficients, slicer/DFE offsets, LBERT modes and patterns, calibration enables, analog measurement muxes, termination codes, and status override behavior.
- Consumer reads using these shifts can decode power-state FSM status, VCO calibration completion and direction, CDR gain state, adaptation tap/status values, statistic counters, IQC status, calibration comparator status, signal-detect values, TX acknowledge/RX detect results, and analog status outputs.
- Reserved fields are explicitly represented with `RESERVED_*__SHIFT` macros. Their presence preserves bit layout but does not imply they are safe for software use.

## Dependencies

- This header is part of the generated AMD register set under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/`.
- The direct include found in this repository is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which uses the DPCS 4.2.3 register metadata for DCN 3.1.6 resources.
- Correct use depends on companion generated offset/base headers for the actual register addresses and on matching mask definitions for the same field names. This requested slice itself exposes only shift macros.
- Register access depends on AMD display/DPCS MMIO helpers and token-pasting register macros outside this chunk.
- The field naming and bit positions mirror repeated lane instances. Lane1, Lane2, and Lane3 groups are related by generated naming patterns, but each lane-specific macro name is a separate API token.

## Risks And Invariants

- Exact generated-map fidelity is the central invariant. Changing any shift value can silently write or decode the wrong bitfield in PHY hardware.
- Macro names are API. Renaming a lane, block, register, field, or suffix can break token-pasting consumers even if the numeric value is unchanged.
- The range starts mid-register: line 102398 continues `LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2`, whose earlier fields and comment header are before this chunk. Chunk-local parsers must not treat the first visible macro as a complete register group.
- The range ends mid-register family: `LANE3_DIG_ASIC_TX_ASIC_IN_0` continues after line 104951. Chunk-local checks will see only `CLK_RDY`, `RESET`, `INVERT`, and `DATA_EN` for that register.
- Lane duplication is intentional. Many Lane2 names mirror Lane1 or Lane3 with the same bit positions; duplicate values are expected and are not evidence of redundant or dead definitions.
- `RESERVED_*` entries should be preserved. Removing them can make automated width inference or generated documentation lose the register's full bit layout.
- Some generated names look suspicious but may be source-database artifacts, such as the earlier Lane1 `RX_PSTATE_P2` field named `RX_P0_ANA_BLEEDER_EN` just before this chunk. Validation should compare against the ASIC register source, not infer corrections from naming alone.
- Because no masks appear in this range, a shift-only validation cannot prove field width. Width must be inferred from masks or neighboring field positions outside this local slice.

## Unresolved Cross-Chunk References

- The beginning of `C20_PHY_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2` is before line 102398, including its comment header and lower field definitions.
- The remainder of Lane3 `C20_PHY_CR0_LANE3_DIG_ASIC_TX_ASIC_IN_0` and later Lane3 TX/RX register groups continue after line 104951.
- Matching `__MASK` definitions for these fields are outside the visible range or absent from this slice; field widths cannot be confirmed here.
- Register offset definitions for these DPCS registers are outside this chunk, so absolute MMIO addresses and base-index selection cannot be resolved locally.
- Runtime users that program these fields are outside the chunk; this report can identify the hardware field surfaces but not every call path or initialization sequence that reaches them.
