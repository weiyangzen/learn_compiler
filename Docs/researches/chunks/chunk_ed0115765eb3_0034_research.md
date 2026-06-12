# Chunk Research: chunk_ed0115765eb3_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 81536-83926

## Scope

This chunk is a data-only slice of the generated DCN 4.1.0 shift/mask header. It contains `#define` constants for DPCS/DPCSSYS CR0 SUPX and LANEX bitfields. There are no functions, structs, enums, inline helpers, include directives, or executable statements in this range.

The requested range contains 2,391 visible macro definitions: 1,099 `__SHIFT` macros and 1,092 `_MASK` macros, grouped under 211 register-comment blocks. The shift/mask count mismatch is caused by a chunk boundary split: the chunk starts with a complete `DPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG_CNT1` block, but ends after only two shift definitions for `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE`; that register's remaining shifts and masks continue after line 83926.

## APIs And Data Defined

The public API is the generated bitfield macro contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted mask value, usually with an `L` suffix.
- Register and field tokens are consumed by AMD display register helpers through token pasting, so exact names are part of the compile-time API.

Major SUPX/common analog groups:

- RTUNE timing and calibration fields: `DPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG_CNT1` and `DPCSSYS_CR0_SUPX_DIG_RTUNE_TX_CAL_CODE`.
- MPLL A/B analog override outputs: `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLA_OVRD_OUT_0..2`, `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0..2`, and PMIX override registers.
- Common RTUNE, analog status, bandgap, async reset, fast-start, and reference-VREG override fields.

Major LANEX digital ASIC override/status groups:

- Lane, TX, RX, and equalizer override inputs and outputs: `DPCSSYS_CR0_LANEX_DIG_ASIC_LANE_OVRD_IN`, `TX_OVRD_IN_0..5`, `RX_OVRD_IN_0..6`, `RX_OVRD_EQ_IN_0..1`, and `RX_OVRD_OUT_0`.
- Lane/TX/RX ASIC-observed inputs and outputs: `LANE_ASIC_IN`, `TX_ASIC_IN_0..2`, `TX_ASIC_OUT`, `RX_ASIC_IN_0..1`, `RX_EQ_ASIC_IN_0..1`, `RX_CDR_VCO_ASIC_IN_0..1`, and `RX_ASIC_OUT_0`.
- OCLA observability and test-related fields.

Major LANEX digital power, calibration, and adaptation groups:

- TX P-state and power-up timing registers: `TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0..5`, plus DCC DAC bank, control, range, select, ack, and address fields.
- RX P-state and power-up timing registers: `RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, `P2`, and `RX_PWRUP_TIME_1..3`.
- RX VCO calibration control, timing, and status: `RX_VCOCAL_RX_VCO_CAL_CTRL_0..2`, `RX_VCO_CAL_TIME_0..1`, and `RX_VCO_STAT_0..2`.
- RX CDR/DPLL controls and status: `RX_CDR_CDR_CTL_0..4`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and `RX_DPLL_FREQ_BOUND_0..1`.
- RX adaptation control and status: `RX_ADPTCTL_ADPT_CFG_0..9`, `RST_ADPT_CFG`, ATT/VGA/CTLE/DFE status fields, VDAC offsets, slicer controls, error levels, adaptation reset, DAC control selects, and CR bank address/data.
- RX statistics/match-control registers: load value, data mask, match controls, stat controls, sample count, stat counters, clock control, and stat stop.
- MPHY low-speed/PWM controls and analog PWM clock stability counter.

Major LANEX analog override and measurement groups:

- Digital-to-analog override outputs for TX, TX termination, TX EQ, RX control, RX power, RX VCO, RX calibration, RX DAC control/select, RX AFE ATT/VGA/CTLE, scope, slicers, IQ phase/sense, calibration DAC, signal-change enables, phase-adjust clock, analog status, MPHY, SIGDET, and TX DCC DAC controls.
- Native analog TX controls: override measurement, power override, alternate bus, ATB1/ATB2 measurement, DCC DAC/control, termination code/control, override clock, miscellaneous controls, select mux, VREG control, and reserved registers.
- Native analog RX controls: clock controls, CDR/deserializer, slicer control, power controls, signal quality, calibration, ATB/reference/measurement registers, and the opening shifts for RX VDAC range.

## Control Flow

There is no direct runtime control flow in this chunk. It provides compile-time constants used by runtime code that reads, writes, or updates DPCS/DPCSSYS registers.

The typical consuming flow is:

1. DCN 4.1.0 display or DMUB code includes `dcn_4_1_0_sh_mask.h` and the matching generated offset header.
2. Register helper macros combine an offset macro such as `ixDPCSSYS_CR0_SUPX_DIG_ANA_MPLLA_OVRD_OUT_0` or `ixDPCSSYS_CR0_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0` with matching field `__SHIFT` and `_MASK` macros from this file.
3. Runtime code performs indexed DPCS register reads, writes, updates, polling, or decode operations.
4. Hardware state changes or is observed for PHY PLLs, lane overrides, transmitter/receiver power sequencing, VCO/CDR/DPLL calibration, receiver adaptation, statistics collection, MPHY behavior, analog overrides, and analog test-bus measurement.

Bad constants in this chunk can therefore affect runtime behavior even though no C branch or call appears here. A wrong shift/mask can make consumers program the wrong analog override bit, poll the wrong status bit, select a wrong DAC/ATB path, or misinterpret calibration/adaptation results.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes by itself.
- Consumer writes can affect RTUNE timings, MPLL A/B enables/resets/calibration/standby, bandgap/reference-VREG behavior, lane loopback/JTAG overrides, TX/RX power states, power-up delays, DCC DAC settings, RX VCO/CDR/DPLL controls, adaptation resets/configuration, MPHY low-speed controls, and many analog override enables.
- Consumer reads can observe RTUNE/analog status, lane/TX/RX ASIC signals, RX VCO calibration status, CDR/DPLL status, adaptation status, stat counters, analog status bits, and ATB measurement state.
- Many fields are single-bit enables, overrides, resets, or status flags; others are packed values such as calibration codes, DAC values, VDAC offsets, DFE taps, ATT/VGA/CTLE values, timing counters, and select fields.
- Masks are already shifted into register position. Consumers should not treat `_MASK` values as unshifted field widths.
- Most visible masks are 16-bit-style values such as `0x0001L`, `0x00F0L`, or `0xFF00L`; this reflects the DPCS indexed register field layout in this region, not a C integer-width limit.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; it supplies the register offsets and base/index metadata for this generated shift/mask contract.
- Direct include evidence in this tree includes `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, which includes `dcn/dcn_4_1_0_sh_mask.h`.
- DPCS/DPCSSYS register offsets with the same register names are also visible in generated `dpcs_*_offset.h` headers, reinforcing that this chunk's `DPCSSYS_CR0_*` macros are indexed DPCS register fields rather than ordinary function-local constants.
- Consumers depend on AMD display register access/update helpers that paste register and field tokens into exact `*_MASK` and `*__SHIFT` identifiers.
- Field-level legal values, sequencing requirements, reset timing, and read/write side effects are not encoded in this header; they depend on DCN 4.1.0 hardware documentation and the runtime PHY/link/display code that uses these macros.

## Risks And Invariants

- Exact generated-register fidelity is the main invariant. Numeric changes can compile cleanly while corrupting low-level display PHY programming.
- Shift/mask pairs must remain aligned. For example, bitfield masks such as `0x3F80L`, `0x007CL`, and `0xFE00L` must match their documented shifts and widths.
- Prefixes encode block and lane scope. Confusing `SUPX` with `LANEX`, TX with RX, or MPLLA with MPLLB would produce valid-looking macros that target the wrong hardware field.
- Override-enable fields and override-value fields are commonly adjacent. Consumers must preserve the intended relationship between an `OVRD`/`OVERRIDE` enable bit and the value bitfield it gates.
- Status fields and control fields share similar names across ASIC, digital, and analog groups. Cross-copying between `_OVRD_IN`, `_ASIC_IN`, `_OVRD_OUT`, and native analog registers is high risk.
- Power-state, reset, calibration, and PLL/CDR/DPLL fields are sequencing-sensitive. This header provides bit positions only; it does not describe safe order, delay, polling, or clear-on-read behavior.
- Repetition across P-states, adaptation config registers, stat counters, and TX/RX analog blocks is intentional generated duplication. Deduplication or hand refactoring would break token-pasted consumers.
- The requested range is not independently complete because the last `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE` register is split across the line boundary.

## Unresolved Cross-Chunk References

- The previous chunk contains the earlier RTUNE/SUPX definitions immediately before `DPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG_CNT1`, including `RTUNE_TXDN_STAT`, `RTUNE_TXUP_STAT`, and `RTUNE_CONFIG_CNT0`.
- The next chunk continues `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE` with remaining shifts and all masks, then continues into `DPCSSYS_CR0_LANEX_ANA_RX_CDR_VREG` and later register blocks.
- The matching offsets, base indexes, and address-space details are outside this chunk in `dcn_4_1_0_offset.h` and related generated DPCS offset headers.
- Runtime call sites that decide when to program these PHY, PLL, adaptation, calibration, statistics, and ATB fields are outside this generated header.
- The authoritative generator or register database for DCN 4.1.0 is not visible in this chunk, so intentional reserved fields, `NC*` fields, duplicate layouts, and hardware-specific gaps cannot be independently validated here.
