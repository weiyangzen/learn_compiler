# Chunk Research: chunk_09e6103c7014_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 48614-51046

## Scope

This chunk is a generated AMD DPCS 4.2.3 register shift/mask header slice. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, branches, loops, or runtime statements.

The visible range contains 2,156 `#define` lines: 1,171 `__SHIFT` constants and 985 `_MASK` constants. Register blocks are introduced by `//DPCSSYS_CR2_*` comments and then expose bit positions and bit masks for 16-bit indexed DPCS registers. The chunk starts at the tail of `DPCSSYS_CR2_LANE2_ANA_TX_ATB2`, so only that register's `RESERVED_15_8_MASK` is visible here; its earlier fields are in the previous chunk. The chunk ends after the two `__SHIFT` definitions for `DPCSSYS_CR2_RAWLANE0_DIG_RX_CTL_RX_DATA_EN_OVRD_CTL`, with the corresponding masks outside this range.

Major visible families are:

- Tail of lane 2 analog TX/RX control and measurement fields, including TX DCC DAC, TX termination, TX clock override, TX miscellaneous controls, RX CDR/clock/slicer/power/squelch/calibration, RX ATB measurement, and reserved analog fields.
- Lane 3 digital ASIC interface fields for TX/RX override and observed ASIC input/output state, including request, reset, P-state, rate, width, MPLL selection, data enable, loopback, repeater/master-lane coordination, and acknowledgements.
- Lane 3 TX power-control fields for P0, P0S, P1, and P2 power-state programming, power-up timing, RX detect timing, and DCC DAC address/data/control handshakes.
- Lane 3 TX/RX status and analog-facing fields, including LBERT/clock-align controls, RX pattern matching/stat counters, digital-to-analog TX override outputs, TX equalization override slices, analog status, DCC calibration override, and analog TX direct controls.
- RAW common (`RAWCMN`) fields for PHY function reset, MPLLA/MPLLB clock divider and bandwidth overrides, spread-spectrum controls, MPLL state controls, SRAM init, OCLA probe controls, supervisor/analog overrides, firmware/id-code registers, RTUNE result arrays, AON common power gating, resource handshakes, VREF status, and reference-range overrides.
- RAW lane 0 (`RAWLANE0`) PCS, FSM, IRQ, PMA, TX control, and RX control fields, including TX/RX PCS override paths, adaptation requests, EQ/directive fields, ATE overrides, fast FSM timing/status flags, IRQ status/clear/mask fields, PCS-to-PMA override bridges, MPHY PWM controls, and early TX/RX control registers.

## APIs And Data Defined

The public API surface is macro names. Consumers include this header and use token-pasted symbolic names to build field updates for indexed DPCS registers.

Each register field is represented by one or both of:

- `DPCSSYS_CR2_<REGISTER>__<FIELD>__SHIFT`, the low bit position for the field.
- `DPCSSYS_CR2_<REGISTER>__<FIELD>_MASK`, the bit mask for the field.

Typical field shapes visible in this chunk include:

- Single-bit enables or status bits, such as `*_OVRD_EN`, `*_REQ`, `*_ACK`, `*_ENABLE`, `*_RESET`, `*_CLK_EN`, `*_DATA_EN`, and IRQ bits.
- Multi-bit packed values, such as `PSTATE`, `RATE`, `WIDTH`, `TX_MAIN_CURSOR`, `TX_PRE_CURSOR`, `TX_POST_CURSOR`, `MPLL_OFF_TIME`, `RX_LOS_MASK_CNT`, `VCO_LD_VAL_OVRD`, `RTUNE_*_VAL_*`, and equalization control slices.
- Reserved masks such as `RESERVED_15_8_MASK`, `RESERVED_15_10_MASK`, and `RESERVED_15_14_MASK`, which preserve generated register layout knowledge even though normal driver code should avoid writing those bits.

Representative blocks:

- `DPCSSYS_CR2_LANE3_DIG_ASIC_TX_OVRD_IN_0` at lines 48835-48859 defines TX override fields for request, P-state, rate, width, MPLLB selection, and data enable, with paired override-enable bits.
- `DPCSSYS_CR2_LANE3_DIG_TX_PWRCTL_TX_PSTATE_P0` through `_P2` at lines 49088-49181 define per-P-state analog/digital enable, reset, data, RX detect, vboost, and DCC compensation calibration bits.
- `DPCSSYS_CR2_LANE3_DIG_ANA_TX_OVRD_OUT` at lines 49432-49462 maps the digital control word driving analog TX clock/data/refgen/VCM/word-clock/MPLL/reset/serial/data-rate/RXDET override state.
- `DPCSSYS_CR2_RAWCMN_DIG_MPLLA_OVRD_IN` and `DPCSSYS_CR2_RAWCMN_DIG_MPLLB_OVRD_IN` at lines 49713-49772 define parallel MPLLA/MPLLB word-divider, TX clock divider, div10/div8 clock enable, and bandwidth override fields.
- `DPCSSYS_CR2_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN` at lines 50124-50148 defines RAWLANE0 TX PCS override state for P-state, low-power disable, width, rate, MPLLB select, MPLL enable, master MPLL state, and TX async enable.
- `DPCSSYS_CR2_RAWLANE0_DIG_IRQ_CTL_IRQ_MASK` at lines 50749-50773 defines a dense interrupt mask word for RX reset/request/rate/P-state/adapt events, lane mode, PH2 calibration, loopback, DCC on-demand, and TX reset/request events.
- `DPCSSYS_CR2_RAWLANE0_DIG_PMA_XF_TX_OVRD_OUT` at lines 50880-50912 defines PMA-side TX request/reset/beacon/async/clock-sync/loopback/data-enable override bits.

## Control Flow

There is no executable control flow in this chunk. The effective control flow is imposed by including driver code:

1. A DCN/DPCS consumer includes `dpcs_4_2_3_offset.h` for indexed register addresses and this `dpcs_4_2_3_sh_mask.h` for fields.
2. Register-table or field-update macros paste a register and field name into `DPCSSYS_CR2_*__*__SHIFT` and `DPCSSYS_CR2_*__*_MASK`.
3. MMIO/indexed-register helpers use the matching offset plus shift/mask constants to read, compose, update, or test hardware register fields.

The direct include found in this repository is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes both `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`. This chunk therefore influences DCN 3.1.6/DPCS programming indirectly through generated constants rather than through callable code.

## State And Data Effects

The chunk itself has no mutable state. Its constants describe hardware state that other code may read or modify.

Hardware state represented by these fields includes:

- Lane 2 and lane 3 analog TX/RX controls: TX termination, DCC DAC, clock enables, VREF, peaking/slew/inversion, RX CDR, RX slicer, RX AFE/DFE/deserializer/loopback/fast-start, squelch, calibration muxes, and ATB measurement selections.
- Lane 3 logical TX/RX state: requests, acknowledgements, reset, P-state, rate, width, low-power disable, data enable, RX detect, beacon/async behavior, master-lane/repeater handshakes, and loopback controls.
- TX power sequencing: per-P-state analog and digital enables, power-up delays, VCM hold, vboost disable timing, RX detect time, reset/serial enable timing, and DCC update/ack state.
- Diagnostic/statistical state: RX pattern match masks, sample counters, statistic counters, OCLA enable/probe fields, LBERT controls, ATE overrides, and FSM monitor/status fields.
- Common PHY state: PHY reset, MPLLA/MPLLB dividers and SSC fields, MPLL state/bank selection, SRAM initialization, RTUNE arrays, power-gating overrides, resource handshakes, VREF calibration status, and reference range overrides.
- RAWLANE0 state: PCS/PMA TX and RX override values, RX adaptation controls, EQ/directive fields, fast FSM calibration/adaptation status, IRQ masks/clear bits, MPHY PWM controls, and TX/RX control FSM options.

Because many fields have separate value and override-enable bits, a consumer often needs to program both for the value to take effect. Misprogramming only the value bit or only the enable bit can leave hardware under automatic control or force an unintended override.

## Dependencies

- Matching offset header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, where registers in this chunk have corresponding `ixDPCSSYS_CR2_*` indexed offsets such as `ixDPCSSYS_CR2_LANE3_DIG_TX_PWRCTL_TX_PSTATE_P0` and `ixDPCSSYS_CR2_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`.
- Direct consumer include: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header and the matching DPCS offset header.
- Neighbor generated variants: `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, `dpcs_3_1_4_sh_mask.h`, and DCN register-map headers contain many similarly named fields. They are useful for comparison but must not be treated as interchangeable with the 4.2.3 ASIC contract.
- Register access helpers and register-table macros are outside this chunk. This header supplies only field positions and masks, not address calculation, locking, register access ordering, or semantic validation.
- The authoritative generator or hardware register database is not present in this chunk; comments and macro names are the available local schema.

## Risks And Invariants

- Generated-map fidelity is the main invariant. Any numeric change to a `__SHIFT` or `_MASK` macro can silently corrupt indexed register programming.
- Shift and mask pairs must remain consistent. For a field with shift `N`, its mask must cover the intended bit width at that offset. Manual edits are high risk because most mistakes still compile.
- Register names and field names are API. Token-pasting consumers depend on exact spelling, including suffixes such as `_OVRD_EN`, `_OVRD_VAL`, `_MASK`, and `__SHIFT`.
- Several registers intentionally expose reserved masks. Code that writes whole registers must preserve or intentionally handle reserved bits; blindly applying visible masks can affect undocumented hardware state.
- Many value bits are paired with override-enable bits. Treating a value macro as sufficient can fail to override hardware state; setting override-enable without the matching value can force a stale value.
- Lane-specific and raw-lane-specific names are not interchangeable. This chunk moves from lane 2 to lane 3 and then to RAWLANE0; copying a field name across lane prefixes may target the wrong logical lane or the wrong register file.
- P-state blocks for P0/P0S/P1/P2 are intentionally repetitive but not identical. For example P2 includes `TX_P2_ALLOW_VBOOST`; assuming exact field parity across states can lose P2-specific behavior.
- Dense IRQ mask and clear/status blocks are easy to misread because many registers share the same event names with status, clear, and mask semantics. A consumer must use the correct register group, not just the event field name.
- Chunk-local completeness checks will see false mismatches at both boundaries: line 48614 is a mask without the preceding field shifts in this chunk, and line 51046 begins a register whose masks are in the next chunk.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of `DPCSSYS_CR2_LANE2_ANA_TX_ATB2`, including its measurement field shifts and masks before the lone `RESERVED_15_8_MASK` visible at line 48614.
- The next chunk contains the remainder of `DPCSSYS_CR2_RAWLANE0_DIG_RX_CTL_RX_DATA_EN_OVRD_CTL`, including masks for `RX_DATA_EN_OVRD_CNT` and `INT_REF_TRCK_CNT`, followed by later RAWLANE0 RX control and additional DPCS register families.
- The file-level include guard, license, earlier lane 0/1/2 definitions, later lanes/raw-lane blocks, and closing `#endif` are outside this chunk.
- Runtime semantics such as required programming order, delay requirements, lock context, and hardware generation quirks must be resolved from the DPCS/DCN driver code that consumes these macros and from the hardware register database.
- Absolute register addresses require the matching offset header and indexed-register access path; this chunk alone only identifies bit positions and masks.
