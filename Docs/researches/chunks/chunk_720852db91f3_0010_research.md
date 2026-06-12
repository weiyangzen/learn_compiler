# Chunk Research: chunk_720852db91f3_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 21547-23904

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header. It contains C preprocessor constants for bit positions and masks in DPCSSYS CR0 supervisor, lane, analog, raw memory, and raw lane registers.

The range is data-only. It contains no functions, structs, enums, runtime branches, or executable statements. It begins inside the `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0` mask block and ends inside `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_PCS_OUT`, so both ends depend on neighboring chunks for complete register-block context.

## APIs And Data Defined

- The public surface is generated `#define` constants named `DPCSSYS_CR0_*__FIELD__SHIFT` and `DPCSSYS_CR0_*__FIELD_MASK`.
- The visible range contains 2,141 `#define` directives: 1,075 shift macros and 1,077 mask macros, with the mismatch caused by chunk boundaries. There are 217 visible register-comment markers and 422 macros for reserved or no-connect fields such as `RESERVED_*` and `NC*`.
- All visible field masks use 16-bit-style mask values such as `0x00000001L`, `0x000003FFL`, or `0x0000FFE0L`, matching the DPCS register-field width style in this generated header.
- The first visible lines are the upper mask half of `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0`, including `MPLLB_RST`, `MPLLB_CAL`, divided clocks, feedback clock, gearshift, standby, and `OVRD_SEL`.
- The last visible line only defines `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_PCS_OUT__ACK__SHIFT`; the matching `ACK_MASK` and reserved-field macros are outside this chunk.

Major visible register families include:

- `DPCSSYS_CR0_SUPX_DIG_ANA_*`: MPLLB override outputs, RTUNE override, analog status, bandgap/reference regulator override, and MPLLA/MPLLB PMIX override fields.
- `DPCSSYS_CR0_LANEX_DIG_ASIC_*`: lane, TX, RX, equalizer, CDR/VCO, ASIC input/output, override input/output, loopback, reset, request/ack, pstate, rate, width, data enable, detector, polarity, MPHY, and OCLA fields.
- `DPCSSYS_CR0_LANEX_DIG_TX_PWRCTL_*`: TX P-state programming for P0/P0S/P1/P2, TX power-up timing, and DCC DAC bank/address/data/range/selection/ack controls.
- `DPCSSYS_CR0_LANEX_DIG_RX_PWRCTL_*`, `RX_VCOCAL_*`, `RX_CDR_*`, `RX_DPLL_*`, and `RX_ADPTCTL_*`: RX P-state programming, power-up timing, VCO calibration control/status, CDR control/status, DPLL frequency bounds, adaptation configuration, adaptation reset, ATT/VGA/CTLE/DFE status, DAC selector, and CR-bank access fields.
- `DPCSSYS_CR0_LANEX_DIG_RX_STAT_*`: receiver statistic/match controls, masks, sample/count registers, stop control, and calibration comparison clock control.
- `DPCSSYS_CR0_LANEX_DIG_MPHY_*`: MPHY RX PWM, low-speed termination, and analog PWM clock-stable count controls.
- `DPCSSYS_CR0_LANEX_DIG_ANA_*`: digital-facing analog TX/RX override and status fields for TX driver, termination, equalization, RX control/power/VCO/calibration/DAC/scope/slicer/IQ/sigdet/MPHY/DCC-DAC paths.
- `DPCSSYS_CR0_LANEX_ANA_TX_*` and `DPCSSYS_CR0_LANEX_ANA_RX_*`: lower-level analog TX/RX controls for measurement override, power override, alternate bus, ATB measurement, DCC DAC, termination code, override clock, miscellaneous TX fields, RX clocks, CDR/deserializer, slicer, power, squelch, calibration, ATB, forced ATB, and reserved registers.
- `DPCSSYS_CR0_RAWMEM_DIG_ROM_CMN0_B0_R0` and `DPCSSYS_CR0_RAWMEM_DIG_RAM_CMN0_B0_R0`: raw 16-bit `DATA` field masks for common ROM/RAM words.
- `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_*`: raw lane PCS TX override and PCS input/output fields for pstate, low-power detect, width, rate, MPLL selection/enable, master MPLL states, async enable override, reset/request/detect-RX request overrides, voltage/current boost, beacon enable, ACK, detector result, enable control, and DWORD clock sync override.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by AMD display code and register helper macros.

The typical use pattern is:

1. A consumer includes `dpcs_4_2_0_offset.h` for register addresses and this file for field shifts/masks.
2. Register-table or helper macros paste a symbolic field name into `DPCSSYS_CR0_*__FIELD__SHIFT` and `DPCSSYS_CR0_*__FIELD_MASK`.
3. MMIO helpers use the mask and shift to extract, set, or update fields in the DPCS register selected by the matching offset macro.

This chunk influences runtime behavior indirectly. Wrong shift or mask constants can make otherwise correct read-modify-write code set the wrong bit, preserve the wrong field, or misread hardware status for PHY power, calibration, signal detection, CDR/VCO, adaptation, or raw PCS state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for DPCS CR0 supervisor and lane registers.
- Consumer writes may affect high-risk PHY state: MPLLA/MPLLB clocking and calibration, bandgap/reference behavior, TX/RX power states, TX cursor/equalization/termination, RX adaptation/DFE/CTLE/VGA/ATT controls, CDR/VCO calibration, signal detection, loopback, MPHY mode, and raw PCS override paths.
- Consumer reads may interpret status fields for analog comparison, clock detect, TX/RX ACK, RX calibration, CDR status, DPLL frequency, adaptation status, RX statistics, analog status, detector results, and raw PCS outputs.
- Many fields are paired value/override-enable controls, for example `*_OVRD_VAL` with `*_OVRD_EN`, or functional fields with `*_OVRD_EN`. Correct state changes require programming both the value and its enable bit according to hardware sequencing rules outside this header.

## Dependencies

- The direct in-tree include found for this specific header is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which includes it beside `dpcs/dpcs_4_2_0_offset.h`, `dcn/dcn_3_1_2_offset.h`, `dcn/dcn_3_1_2_sh_mask.h`, and `yellow_carp_offset.h`.
- The matching address dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; this chunk supplies bitfield layout but not register offsets such as `ixDPCSSYS_CR0_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0` or `ixDPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN`.
- Register access depends on AMD display register helpers included after the generated headers in `dcn31_resource.c`, especially the token-pasting and read/write/update machinery from `reg_helper.h` and related DC resource code.
- Neighbor DPCS headers such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and older DPCS revisions define similar field names for related ASICs, but this file is the DPCS 4.2.0-specific contract used by the DCN 3.1 resource path.
- The authoritative generator or hardware register database is not present in this chunk, so field meanings beyond names, bit positions, masks, and reserved ranges must be validated externally.

## Risks And Invariants

- Exact numeric fidelity is the central invariant. A single wrong mask or shift can silently corrupt PHY register programming while still compiling.
- Field names are part of the API. Token-pasting consumers depend on exact register, field, `__SHIFT`, and `_MASK` spelling.
- Shift/mask pairs must stay aligned. A shift value that does not match the low bit of its mask will break generic field update/extract helpers.
- Reserved and `NC` fields are explicitly represented. Consumers and validators should not treat these as programmable feature bits without hardware documentation.
- The many override controls are hazardous if enabled without the corresponding value field or without the required hardware sequence. In this chunk, override-style macros dominate the SUPX, ASIC lane, DIG_ANA, analog, and RAWLANEX groups.
- Duplicate or repeated field shapes are expected across P-states, TX/RX paths, analog/digital mirrors, and raw/non-raw lane views. Mechanical deduplication or renaming would be unsafe.
- This requested range is not standalone. It starts mid-register and ends mid-register, so pair-count checks and register-block completeness checks must account for cross-chunk continuation.

## Unresolved Cross-Chunk References

- Lines before 21547 contain the `__SHIFT` macros and lower mask fields for `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0`; this chunk only sees its upper masks.
- Lines after 23904 contain the remaining fields for `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_PCS_OUT`, including at least the matching mask for the visible `ACK__SHIFT`, and continue into the rest of the RAWLANEX RX/PCS register definitions.
- Full field-level validation requires matching each macro here against `dpcs_4_2_0_offset.h` register names and against the generated source database, neither of which is included in this chunk.
- Runtime semantics and sequencing for DPCS PHY programming are outside this header in DCN 3.1 resource/PHY/link code and in hardware documentation.
- The include guard, license header, and closing `#endif` are outside this range, so this slice cannot be compiled or audited as a complete header by itself.
