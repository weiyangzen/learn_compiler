# Chunk Research: chunk_bd7264729f8a_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 45360-47711

## Scope

This chunk is a middle slice of the generated DPCS 4.2.2 shift/mask header for AMD display PHY control/status registers. It contains C preprocessor constants only: field-position `__SHIFT` macros and field-bit `MASK` macros for `DPCSSYS_CR2` supervisor and lane registers.

The range starts inside the `DPCSSYS_CR2_SUP_ANA_MPLLA_CTR1` register definition, after its first two shift fields were defined in the previous chunk. It then covers the rest of MPLLA control, most analogous MPLLB analog/digital PLL control, supervisor clock/reset and resistor-tuning fields, CR2 Lane0 digital/analog TX/RX support fields, and CR2 Lane1 digital ASIC/TX/RX fields through `DPCSSYS_CR2_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0S`. The range ends before the next visible register, `DPCSSYS_CR2_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`, completes in the following chunk.

This slice has 2,147 `#define` lines: 1,076 `__SHIFT` definitions and 1,071 `MASK` definitions. The five-definition difference is explained by the chunk starting mid-register.

## APIs And Data Defined

- The public API is generated macro data named `DPCSSYS_CR2_*__<FIELD>__SHIFT` and `DPCSSYS_CR2_*__<FIELD>_MASK`.
- Shift macros encode the low bit position of a field, usually as a small hexadecimal integer such as `0x0`, `0x7`, or `0xf`.
- Mask macros encode the raw field mask within the register, consistently using 32-bit-looking hexadecimal literals with an `L` suffix, for example `0x00000001L`, `0x0000FF00L`, or `0x0000F800L`.
- Most visible registers are 16-bit field maps: many definitions include explicit `RESERVED_15_*` masks, and full-width data/address fields use `0x0000FFFFL`.
- The source is not self-contained for addressing. The matching offset names live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`, where the same register names are exposed with an `ix` prefix.

Major visible register families include:

- CR2 supervisor analog MPLLA and MPLLB PLL fields: `MISC`, `OVRD`, `ATB`, `CTR`, and `RESERVED` registers for PLL current/voltage/reference controls, charge-pump and loop-filter fields, calibration/lock controls, bypasses, and analog test-bus measurement selectors.
- CR2 supervisor digital MPLLA and MPLLB power-control fields: `MPLL_PWR_CTL_MPLL_OVRD`, `STAT`, `MPLL_DAC_MAXRANGE`, `MPLL_TIMERS*`, `MPLL_CAL`, `MPLL_ANA_DAC_OUT`, and `SSC_GEN_SPREAD_TYPE`.
- Supervisor clock/reset and tuning fields: bandgap/reference power-up timers, `REF_VPHUD`, resistor-tuning debug/config/status, RX/TX set values, RX/TX status values, count configuration, and TX calibration code.
- Supervisor digital-to-analog override/status fields: `ANA_MPLLA_OVRD_OUT_*`, `ANA_MPLLB_OVRD_OUT_*`, `ANA_RTUNE_OVRD_OUT`, `ANA_STAT`, `ANA_BG_OVRD_OUT`, and MPLL PMIX override outputs.
- CR2 Lane0 digital ASIC interface fields: lane override inputs, TX override input/output registers, RX override output, ASIC input/output registers, and TX override output extension fields.
- CR2 Lane0 TX power/control and diagnostics: TX power-state programming for `P0`, `P0S`, `P1`, and `P2`; TX power-up timing registers; DCC CR-bank and DAC control/status/address fields; clock-alignment control; LBERT transmit pattern control; and RX-stat match/counter/control registers.
- CR2 Lane0 analog TX fields: TX override output controls, term-code overrides, EQ overrides, status bits, DCC DAC overrides, measurement overrides, TX power overrides, alternate bus, ATB controls, DCC DAC/control, term-code control, clock overrides, and miscellaneous/reserved TX analog controls.
- CR2 Lane1 digital ASIC interface fields: lane override, TX override input/output, RX override input/output, RX equalizer override input, TX/RX ASIC input/output, CDR/VCO ASIC inputs, OCLA, and TX override extension fields.
- CR2 Lane1 TX power/control fields: the same TX power-state, timing, DCC CR-bank/DAC, clock-alignment, and LBERT control shape visible for Lane0.
- CR2 Lane1 RX power-control fields: complete `RX_PSTATE_P0` and complete `RX_PSTATE_P0S` field maps are visible at the end of the chunk.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants used by register access macros and tables.

The normal consuming flow is:

1. DCN 3.1.5 resource code includes `dpcs_4_2_2_offset.h` and `dpcs_4_2_2_sh_mask.h`.
2. Register-table macros paste a register or field token into the generated `ix...`, `...__SHIFT`, and `..._MASK` names.
3. MMIO helpers use the offset header to locate a register and the shift/mask header to pack, unpack, or update individual fields.
4. The resulting writes drive display PHY PLL setup, power sequencing, calibration, lane override state, TX/RX power state, DCC DAC configuration, test/debug counters, and analog status collection.

Because these are macros, a wrong field value changes control flow only indirectly: consumers may branch on a decoded status bit, poll the wrong ready/lock bit, or write a malformed register value during link/lane initialization.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes by itself.
- Its constants define the bit-level software contract for CR2 DPCS register state.
- Consumer writes can affect MPLLA/MPLLB enable/reset/calibration/lock state, spread-spectrum control, power-up timing, reference/bandgap power sequencing, resistor tuning, TX lane power states, RX lane power states, DCC calibration DACs, and debug/test-bus selection.
- Consumer reads can decode PLL status, RTUNE status, analog status, TX/RX ASIC status, RX statistic counters, DCC DAC acknowledgements, and lane status fields.
- Lane0 and Lane1 repeat many field shapes. This repetition is part of the hardware API: code or generated tables may rely on exact instance-specific prefixes even when bit positions match.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` directly includes this header together with `dpcs_4_2_2_offset.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h` is the paired offset header. It supplies register offsets such as `ixDPCSSYS_CR2_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD` and `ixDPCSSYS_CR2_LANE1_DIG_TX_PWRCTL_TX_PSTATE_P0`.
- DPCS base segment values are supplied by the including resource code, for example the `DPCS_BASE__INST0_SEG*` definitions visible in `dcn315_resource.c`.
- Downstream register-list and access helpers in AMD display code depend on the exact token names and suffix conventions. The visible chunk does not define those helpers.
- Nearby ASIC variants, including `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, and other DPCS 4.2.x headers, have closely related register shapes but are separate hardware contracts.

## Risks And Invariants

- The key invariant is generated-register-map fidelity. A changed shift or mask can silently pack a field into the wrong bits or decode the wrong hardware status.
- Shift and mask macros must remain paired by field name. This chunk begins with masks for `DPCSSYS_CR2_SUP_ANA_MPLLA_CTR1__ctr_icp_int` and `ctr_vref_en` whose shifts are outside the requested range.
- Reserved masks are still part of the register contract. Treating `RESERVED_*` fields as disposable can break read/modify/write masking logic or reserved-bit preservation in consumers.
- Many analog and PLL fields are calibration, bypass, reset, or override controls. Incorrect use can plausibly prevent link training, PLL lock, lane power-up, RX detection, or DCC calibration.
- The Lane0/Lane1 naming pattern is repetitive and easy to miscopy. A token with the correct field name but wrong lane prefix would compile when referenced deliberately, yet point consumers at a different lane's bit layout.
- Status and control fields share similar names across `OVRD_IN`, `OVRD_OUT`, `ASIC_IN`, and `ASIC_OUT` registers. Automated grouping must not merge these directions.
- Width assumptions should be derived from masks, not from names alone. Some fields are one bit, while timing, counter, DAC, address, pattern, and reserved fields can span multiple bits.
- The chunk is not a complete header unit. It depends on the file-level include guard and earlier/later definitions outside the line range.

## Unresolved Cross-Chunk References

- Lines immediately before 45360 contain the start of `DPCSSYS_CR2_SUP_ANA_MPLLA_CTR1`, including at least the `ctr_icp_int` and `ctr_vref_en` shift definitions. This chunk only sees the later shifts and all masks for that register.
- Lines after 47711 continue CR2 Lane1 RX power-control definitions, starting with `DPCSSYS_CR2_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`; later RX power states and additional Lane1/LaneX/CR2 blocks are outside this chunk.
- The corresponding offset macros, address ranges, and base-index mechanics are outside this file and must be resolved through `dpcs_4_2_2_offset.h` and DCN 3.1.5 resource setup.
- The C code that uses these fields to sequence PHY, PLL, lane, RTUNE, DCC, and LBERT operations is outside the chunk. Field semantics visible here are inferred from generated names, not from behavioral code in this slice.
- The hardware register generator or authoritative register database is not present in this chunk, so reserved-field meanings, reset defaults, legal values, and side effects cannot be verified locally.
