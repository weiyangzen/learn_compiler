# Chunk Research: chunk_75964d23129e_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 47712-50069

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register-field bit shifts and masks, plus generated comments naming register groups. There are no C functions, structs, enums, storage objects, branches, loops, or direct MMIO accesses in this range.

The requested range contains 2,140 visible `#define` lines: 1,071 `__SHIFT` macros and 1,069 `_MASK` macros. It starts in the middle of `DPCSSYS_CR2_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0S`, after most of that register's definitions have already appeared, and ends in the middle of `DPCSSYS_CR2_LANE2_DIG_RX_LBERT_CTL`, after the first three shift definitions and before the matching masks.

## APIs And Register Blocks

The API surface is the generated macro namespace consumed by AMDGPU display/DPCS register helpers. Each complete field normally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset of the field within a 16-bit or 32-bit hardware register word.
- `<REGISTER>__<FIELD>_MASK`, the bit mask for that same field.

Major visible register families are:

- Tail of lane 1 RX power/VCO/link-test definitions. The chunk begins with the final `LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0S` mask, then defines `PSTATE_P1/P2`, RX power-up timing, RX VCO calibration controls/timers/status, XAUI comma mask, LBERT control/error, CDR controls/status, DPLL frequency/bounds, adaptive equalization controls/status, RX statistic/match/counter controls, and MPHY RX controls.
- Lane 1 digital-to-analog override and status outputs. These include TX override, TX termination code, TX equalization, RX control/power/VCO override, RX calibration, DAC control, AFE attenuation/VGA/CTLE, scope/slicer controls, analog IQ/phase/sense/change-enable bits, status registers, SIGDET overrides, and TX DCC DAC override fields.
- Lane 1 analog TX and RX controls. The visible analog blocks include TX override measurement, TX power override, alternate bus, ATB controls, DCC DAC/control, termination code and clock override controls, TX miscellaneous/reserved registers, RX clock/CDR/DES/slicer/power/squelch/calibration/ATB measurement and force registers, and RX reserved storage.
- Beginning of lane 2 digital ASIC interface and override blocks. The lane 2 section starts at `DPCSSYS_CR2_LANE2_DIG_ASIC_LANE_OVRD_IN` and covers TX/RX override input and output buses, lane/TX/RX ASIC input and output buses, RX equalization and CDR/VCO ASIC input fields, OCLA, and additional TX/RX override groups.
- Lane 2 TX power and DCC controls. These include TX P-states `P0/P0S/P1/P2`, TX power-up timing registers, DCC CR bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT control.
- Lane 2 RX power/VCO beginning. The chunk defines RX P-states `P0/P0S/P1/P2`, RX power-up timing, RX VCO calibration controls/timers/status, and XAUI comma mask. It ends while defining `DPCSSYS_CR2_LANE2_DIG_RX_LBERT_CTL`, so that register is incomplete in this chunk.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created elsewhere by source files that include this generated header together with the matching DPCS 4.2.2 offset header and use register helpers to read, update, or write hardware registers.

The hardware flows implied by the field names include:

- RX power sequencing: selecting P-state-specific analog AFE, clock regulator, analog clock, deserializer, CDR, VCO reset/calibration/continuous calibration, and digital clock enable bits.
- RX timing and VCO calibration: programming AFE/VREG/clock/CDR/DESER/VCO wait times, calibration counters, frequency tune starts and steps, skip controls, status polling, and final VCO counter/correct/up indicators.
- Link bring-up and diagnostics: configuring CDR phase detector behavior, DPLL frequency/bounds, LBERT generation/error reporting, XAUI comma alignment masks, MPHY low-speed PWM/termination, statistic match/count controls, and debug/OCLA paths.
- Adaptive equalization: configuring adaptation modes, reset behavior, DAC control selects, ATT/VGA/CTLE/DFE tap status, slicer offsets, and error slicer level fields.
- Analog override and measurement paths: overriding or observing TX/RX power, termination, EQ, VCO, DAC, DCC, SIGDET, ATB, clock, calibration, and miscellaneous analog fields for lane 1 and lane 2.

Ordering constraints, polling loops, write-one-to-clear semantics, legal value ranges, and side effects are not encoded by these macros; they must be supplied by the consuming driver logic and hardware register specification.

## State

This chunk defines immutable compile-time constants. The runtime state represented by those constants is hardware state in DPCSSYS CR2 lane 1 and lane 2 registers:

- Configuration state: RX/TX P-state enables, power-up timing, VCO calibration knobs, CDR/DPLL tuning, adaptive equalization settings, TX/RX analog overrides, DCC DAC selection, clock alignment, low-speed MPHY control, and LBERT modes.
- Live status state: VCO FSM/done/correct/up fields, CDR status, adaptive ATT/VGA/CTLE/DFE tap status, statistic counters, analog status bits, DCC DAC acknowledgement, ASIC output buses, and LBERT error counts.
- Reset/request/control state: P-state VCO resets, adaptation resets, TX/RX power override enables, calibration resets/skips, DCC DAC controls, clock/test/reset controls, and interface override selection bits.
- Data windows and buses: CR bank address/data, generic ASIC TX/RX input/output buses, ATB measurement/control values, DAC/VDAC offsets, termination codes, DPLL frequency values, statistic match masks, and reserved/spare fields.

The macros are untyped integer constants. Consumers must apply the corresponding mask and shift to the correct register instance and preserve the expected unsigned register width.

## Dependencies

- Depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h` for the matching MMIO/register addresses. This file only defines bit positions and masks.
- Depends on AMDGPU display/DPCS register access conventions that token-paste register and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macro names.
- Depends on driver code outside this header for sequencing, polling, power management, reset handling, link training, diagnostic enablement, and legal values for enumerated-looking fields.
- Depends on the generated ASIC register database for DPCS 4.2.2. The lane 1 and lane 2 blocks are highly regular generated structures and should be regenerated from the authoritative source rather than manually edited.
- Related DPCS revision headers in the same directory can expose homologous field names, but they are separate ASIC contracts and are not interchangeable without checking masks, shifts, and register offsets.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit shift or mask error can silently program adjacent analog, power, calibration, or diagnostic fields.
- Boundary incompleteness is material. The first line is only the final `LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0S__RESERVED_15_11_MASK`; the matching shifts and other masks are in the preceding chunk. The final visible register, `LANE2_DIG_RX_LBERT_CTL`, has only its shift definitions in this chunk; its masks follow in the next chunk.
- Lane instance prefixes are part of the API contract. Many lane 1 and lane 2 blocks are structurally similar, so an incorrect `LANE1`/`LANE2` prefix can compile while targeting the wrong physical lane.
- Several field names include `MASK` or reserved ranges in the hardware name, producing generated symbols such as `XAUI_COMM_MASK_MASK` and many `RESERVED_*_MASK` entries. Scripts and consumers must distinguish the hardware field name from the generated suffix.
- High-bit masks such as `0x00008000L` and wider 32-bit bus masks elsewhere in this generated file require unsigned bit handling. Signed intermediate arithmetic or truncated storage can corrupt field extraction/update.
- Reset, override, calibration, DCC, and power-control fields likely have hardware side effects invisible in this header. Incorrect write ordering can cause link training failures, stuck calibration, unstable clocks, or analog lane misconfiguration.
- Reserved fields are explicitly named and masked but should not be repurposed by consumers unless the ASIC specification says they are writable.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `DPCSSYS_CR2_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0S` and earlier lane 1 RX power-state definitions, including `PSTATE_P0`.
- The following chunk contains the masks for `DPCSSYS_CR2_LANE2_DIG_RX_LBERT_CTL`, `LANE2_DIG_RX_LBERT_ERR`, later lane 2 CDR/DPLL/adaptation/statistic/analog definitions, and subsequent DPCS register groups.
- The matching offset header is needed to map these field macros to concrete register addresses and lane instances.
- The generated source database or hardware specification is needed for reset values, legal enumerations, side-effect semantics, and timing requirements.
- External AMDGPU display/DPCS implementation files decide when these fields are read or written, how lane 1 and lane 2 state transitions are ordered, and which diagnostics/overrides are valid for a given ASIC mode.
