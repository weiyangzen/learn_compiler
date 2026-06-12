# Chunk Research: chunk_b5cc6dc6db01_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 31015-33380

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header for AMD display PHY/control registers. It is data-only C preprocessor content: no functions, structs, enums, or executable statements are defined here.

The requested range starts inside the mask half of `DPCSSYS_CR1_LANE2_DIG_ANA_RX_ANA_SIGNALS_CHANGES_ENABLE`, then covers the end of CR1 lane 2 digital/analog RX and TX field definitions, a large CR1 lane 3 register-field span, common raw PHY/MPLL fields, raw lane 0 PCS crossbar fields, and the beginning of raw lane 0 FSM fast-status fields. The range ends inside `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP`: the `RESERVED_15_1_MASK` macro for that register is on the next line outside this chunk.

## APIs And Data Defined

- The public surface is 2,138 `#define` macros that expose bit shifts and masks for DPCS indexed registers.
- Macro names follow the generated shape `DPCSSYS_CR1_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR1_<REGISTER>__<FIELD>_MASK`.
- The chunk contains 1,068 visible `__SHIFT` macros and 1,070 visible `_MASK` macros. The extra visible masks come from chunk boundaries: line 31015 starts after the matching shifts for `DPCSSYS_CR1_LANE2_DIG_ANA_RX_ANA_SIGNALS_CHANGES_ENABLE`, and line 33380 ends before one mask for `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP`.
- Every value is a numeric preprocessor constant, commonly a low-bit shift such as `0x0`, `0x1`, or `0xf`, and a mask literal such as `0x00000001L`, `0x0000FFFEL`, or `0x00008000L`.
- The chunk describes field layout only. The matching register indexes live in `dpcs_4_2_0_offset.h`, for example `ixDPCSSYS_CR1_LANE3_DIG_ASIC_TX_OVRD_IN_0 0x1301` and `ixDPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP 0x302f`.

Major visible register families include:

- CR1 lane 2 digital/analog tail fields: RX analog phase-adjust clock, status, termination override, MPHY/PWM override, signal-detect thresholds/calibration, TX DCC DAC override, fast-start/loopback override, TX analog measurement/power/ATB/DCC/term/misc registers, and RX clock/CDR/SLC/power/signal-detect/calibration/ATB registers.
- CR1 lane 3 ASIC-facing fields: lane override, TX override inputs and outputs, RX override outputs, ASIC input/output mirrors, P-state/rate/width/MPLL/data-enable fields, and term/equalization fields.
- CR1 lane 3 TX power-control and calibration fields: P-state programming, power-up timing, DCC CR bank address/data, DCC DAC control/range/select/ack/address, clock alignment, and LBERT control.
- CR1 lane 3 RX statistic fields: load values, data masks, match controls, statistic controls, sample counts, statistic counters, calibration compensation clock control, and statistic stop control.
- CR1 lane 3 analog TX fields: TX override output, term-code override, EQ override banks, status, DCC DAC override, measurement, power override, ATB buses, term code/control, override clocks, and miscellaneous/reserved registers.
- CR1 raw common fields: common control, MPLLA/MPLLB override and SSC controls, lane FSM extension, MPLL state, TX calibration code, SRAM init done, OCLA, SUP analog override, PCS/FW IDs, AON RTUNE RX/TX values for 0-7, SRAM bitline config, power-gate override, supply override, VREF stats, resistor override, reference range, and misc config.
- CR1 raw lane 0 PCS/XF fields: TX/RX override inputs and outputs, TX/RX PCS input/output mirrors, adaptation ACK/FOM, directed TX pre/main/post cursor requests, lane number, reserved registers, ATE override, RX EQ and termination override fields, RX PH2 calibration, and TX/RX reset/request/data-enable controls.
- CR1 raw lane 0 FSM fields: manual FSM override control, memory address monitor, status monitor, and single-bit fast flags for RX startup/adapt/calibration/bypass/reference/IQ, supply, TX common mode, TX RX detect, and the visible part of RX power-up.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by display driver code through token-pasting register helpers that combine a register name with its `__SHIFT` and `_MASK` field constants.

Typical consuming flow:

1. A DCN implementation includes `dpcs_4_2_0_offset.h` and `dpcs_4_2_0_sh_mask.h`.
2. Register-table macros record indexed-register offsets such as `ixDPCSSYS_CR1_*` and field descriptors built from `DPCSSYS_CR1_*__FIELD__SHIFT` plus `DPCSSYS_CR1_*__FIELD_MASK`.
3. Read/modify/write helpers use the shift and mask constants to clear, insert, extract, or test a field in a 16-bit-style hardware register value carried in a 32-bit C integer.
4. The resulting register access affects PHY lane setup, TX/RX power sequencing, PLL/common control, adaptation, equalization, calibration, test/ATE paths, and status polling.

Because this header is compile-time data, control-flow risk is indirect: an incorrect field constant can cause later code to write the wrong bit, miss a status bit, or preserve/overwrite reserved bits while the surrounding C control flow still appears correct.

## State And Data Effects

- The chunk itself has no mutable state and performs no IO.
- Its constants define how later MMIO/indirect-register access interprets DPCS register state.
- Consumer-visible state includes lane 2 and lane 3 analog TX/RX state, CR1 lane 3 link power and rate controls, signal detection, termination, TX equalization, DCC calibration, MPHY/PWM controls, raw common MPLLA/MPLLB and AON calibration state, raw lane 0 PCS TX/RX request/reset/data-enable paths, RX adaptation/equalization values, and raw lane 0 FSM status/fast flags.
- Reserved masks are part of the state contract. Even though fields named `RESERVED_*` are not normal software knobs, their masks document occupied bits and help preserve unknown hardware state during updates.
- Many override fields appear in value/enable pairs, such as `*_OVRD_VAL` plus `*_OVRD_EN`, or data fields plus `*_OVRD_EN`. Correct consumers must set both the desired value field and its enable bit when forcing hardware behavior.
- Some status-oriented fields are readback/monitor fields, for example RX/TX analog status, DCC DAC ACK, statistic counters, FSM state, and calibration result bits. Writing to these as if they were normal controls would be hardware-contract dependent and risky.

## Dependencies

- The matching offset/index header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; this chunk's field macros are meaningful only when paired with the matching `ixDPCSSYS_CR1_*` register constants.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` directly includes both `dpcs/dpcs_4_2_0_offset.h` and `dpcs/dpcs_4_2_0_sh_mask.h` for the DCN 3.1 resource implementation.
- Field consumers use AMD display register helper patterns such as `LE_SF(...)`, `SRI_IX(...)`, and lower-level register update helpers from `reg_helper.h` and the DC link/resource code.
- Neighbor generated DPCS headers, including `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`, contain corresponding generated fields for related ASIC revisions. They are useful for comparison but are not interchangeable contracts.
- Hardware semantics ultimately depend on the DPCS register specification or generator database, which is not present in this chunk.

## Risks And Invariants

- Exact generated-register fidelity is the main invariant. A one-bit shift error or mask-width error can silently corrupt link training, PHY power sequencing, calibration, or status handling.
- Shift and mask pairs must remain aligned by register and field name. The header relies on token-pasting users finding the exact `__SHIFT` and `_MASK` spellings.
- The chunk is not syntactically or semantically standalone. It starts after shifts for `DPCSSYS_CR1_LANE2_DIG_ANA_RX_ANA_SIGNALS_CHANGES_ENABLE` and ends before the final mask for `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP`.
- Reserved fields must not be casually removed. They describe valid bit coverage and help avoid accidental reserved-bit writes when composing masks.
- Override value/enable pairs are easy to misuse: setting a value without the corresponding enable generally does not force hardware, while enabling an override with a stale value can force the wrong state.
- Register families are heavily repeated across lanes and ASIC revisions. Copying a lane 2 field into lane 3, CR0 into CR1, or raw lane 0 into another raw lane can compile if the name exists elsewhere but target the wrong hardware path.
- Some masks use full 32-bit-looking literals for 16-bit register layouts, while sibling ASIC headers sometimes use shorter literal formatting. Formatting differences should not be treated as semantic differences unless the numeric value changes.
- Generated ordering mirrors the register database and matching offset header. Reordering may not affect preprocessing directly, but it makes cross-file audits and generated diffs harder and can hide accidental insert/delete drift.

## Unresolved Cross-Chunk References

- Lines before 31015 contain the shifts and register comment for `DPCSSYS_CR1_LANE2_DIG_ANA_RX_ANA_SIGNALS_CHANGES_ENABLE`; this chunk only sees its three mask macros.
- Line 33381 contains `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP__RESERVED_15_1_MASK`, completing the register that begins at line 33377.
- The rest of raw lane 0 FSM status/fast/control fields continues after this range, including VCO wait/calibration, common-calibration status, continuous calibration/adaptation flags, lock/IRQ fields, and later raw lane blocks.
- The matching `ixDPCSSYS_CR1_*` register offsets are outside this file in `dpcs_4_2_0_offset.h`; absolute indexed-register addressing cannot be validated from this chunk alone.
- The C code that decides when to program these fields is outside the chunk, primarily in DCN resource/link encoder and register-helper users.
- The source generator or hardware register specification is outside the repository slice, so the reason for gaps, reserved regions, and field widths cannot be independently proven from this range alone.
