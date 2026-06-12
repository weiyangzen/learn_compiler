# Chunk Research: chunk_4fce1d924c7b_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: `40610-42973`

## Scope

This chunk is a middle slice of the generated AMD DPCS 4.2.0 ASIC register shift/mask header. It contains C preprocessor constants for hardware register bitfields, not executable logic. The range starts with the final two masks for `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR4`, then covers complete and partial register groups through the early shift definitions for `DPCSSYS_CR1_LANEX_DIG_ANA_SIGDET_OVRD_OUT_2`.

The visible pattern is mechanical:

- `//<REGISTER>` comments delimit register field groups.
- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset of a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that field.

Within the requested lines there are 2,133 visible `#define` lines: 1,068 shift definitions and 1,065 mask definitions. The count differs because the chunk begins and ends inside register groups. There are 231 visible register comments.

## APIs And Data Defined

This chunk exports only preprocessor macros. It declares no functions, structs, enums, variables, inline helpers, or callable APIs. The macros are intended for inclusion by AMDGPU display/link code and by generated register access tables that combine register addresses with field masks and shifts.

The first visible area continues supervisor/reference clock 1 MPLL analog definitions:

- `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR4` masks are completed from the previous chunk.
- `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR5`, `MPLLA_RESERVED1`, and `MPLLA_RESERVED2` define standby, spread/lock calibration, bypass, DLL, and reserved analog control fields.
- The `MPLLB` analog mirror follows with `MISC1`, `MISC2`, `OVRD`, `ATB1` through `ATB3`, `CTR1` through `CTR5`, and reserved blocks. These cover PLL bias/reference controls, analog test bus selection, PLL charge-pump/filter fields, calibration/lock controls, override-enable bits, and reserved fields.

The supervisor digital MPLL and clock/reset area defines:

- `DPCSSYS_CR1_SUPX_DIG_MPLLA_*` and `DPCSSYS_CR1_SUPX_DIG_MPLLB_*` power-control, status, DAC max-range, timer, calibration, analog DAC output, and spread-spectrum type fields.
- `DPCSSYS_CR1_SUPX_DIG_CLK_RST_*` background/reference power-up timing and reference voltage/power-hold fields.
- `DPCSSYS_CR1_SUPX_DIG_RTUNE_*` configuration, status, set-value, stat, count, and TX calibration-code fields for receiver/transmitter termination tuning.
- `DPCSSYS_CR1_SUPX_DIG_ANA_*` output override/status fields for MPLLA/MPLLB, rtune, bandgap, and PMIX analog control.

The lane digital ASIC interface area covers lane, TX, and RX handoff/override fields:

- `DPCSSYS_CR1_LANEX_DIG_ASIC_LANE_OVRD_IN` and `LANE_ASIC_IN` provide lane-level power, enable, reset, and status/sideband fields.
- TX override and ASIC input/output blocks include P-state selection, rate, width, drive, pre-emphasis, termination, loopback, DCC, equalization, TX idle/detect, and related override-enable fields.
- RX override and ASIC input/output blocks include RX power state, rate, width, CDR/VCO controls, equalization controls, termination, squelch/signal-detect, PWM/low-speed mode, adaptation and lock status, and related override-enable fields.
- `DPCSSYS_CR1_LANEX_DIG_ASIC_OCLA` exposes on-chip logic analyzer style selection/control fields.

The lane TX/RX control area defines link bring-up, test, calibration, and status bitfields:

- TX power-control P-state blocks `TX_PSTATE_P0`, `P0S`, `P1`, and `P2`, plus TX power-up timers, DCC CR-bank address/data, DAC control/range/select/ack/address, clock alignment, and TX LBERT control.
- RX power-control P-state blocks `RX_PSTATE_P0`, `P0S`, `P1`, and `P2`, plus RX power-up timers, VCO calibration controls/timers/status, XAUI common mask, RX LBERT control/error, CDR controls/status, DPLL frequency and bounds, adaptation configuration/status, and RX statistics match/counter/control fields.
- MPHY low-speed/PWM and termination fields appear near the end of the digital RX-stat section.

The lane digital-to-analog override/status area defines:

- TX analog override fields for clock shifting, RX detect, loopback, term-code output and self-clear clocking, EQ taps, and TX DCC/equalization override outputs.
- RX analog override fields for CTL, power, VCO, calibration muxes/DAC controls, AFE attenuation/VGA/CTLE, scope capture, slicer controls, IQ phase/sense controls, update pulses, status, termination-code overrides, MPHY controls, and signal-detect high/low-frequency threshold/calibration fields.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants that are substituted by the C preprocessor.

The implicit consumer flow is:

1. Driver code or generated register tables choose a DPCS register, usually with a matching address macro from a sibling generated header.
2. A field value is shifted by the `__SHIFT` value and masked with the corresponding `_MASK`, or a read value is masked and shifted down.
3. Low-level MMIO helpers write or read the hardware register.
4. The hardware state affected is PLL, clock/reset, termination tuning, lane TX/RX power state, CDR/VCO calibration, adaptation, statistics, and analog override/status state.

This header does not perform branching, locking, validation, I/O, register reads, or register writes by itself.

## State And Data Effects

The macros have no storage and cause no direct state mutation. They describe bit positions in memory-mapped hardware registers. State represented by the visible definitions includes:

- MPLLA/MPLLB analog PLL state: bias/reference controls, charge pump/filter values, standby, lock/calibration, bypass modes, analog test bus selection, and reserved hardware bits.
- Supervisor digital PLL and clock state: MPLL power control/status, calibration/timer values, spread-spectrum selection, background/reference power-up sequencing, and rtune calibration/status.
- Lane ASIC interface state: TX/RX power states, reset/enable handoff, link rate/width, electrical settings, sideband values, override controls, and returned status fields.
- TX datapath state: P-state programming, power-up timing, DCC calibration CR-bank access, DAC control/range/selection, clock alignment, and TX LBERT testing.
- RX datapath state: P-state programming, VCO calibration, CDR/DPLL configuration, adaptation coefficients/status, statistics collection, LBERT testing, MPHY low-speed/PWM control, and termination controls.
- Analog lane override/status state: TX/RX termination, equalization, DCC, AFE, CTLE, slicer, scope, IQ phase, calibration DAC, signal detect, and status reporting.

Correctness relies on the invariant that every field's mask width and least-significant set bit match its shift. The file does not locally enforce that invariant with static assertions.

## Dependencies

This chunk depends on the broader generated AMDGPU register ecosystem:

- File-level include guards, license/provenance comments, and earlier/later register groups are outside this line range.
- Matching register address macros are not in this `_sh_mask.h` chunk; they are expected in sibling generated DPCS register header files.
- Consumers generally access these constants through AMDGPU/DC register helper macros and generated field tables rather than by calling anything in this file.
- Exact macro names are part of a generated hardware ABI surface. Downstream code can depend on the instance names (`SUPX`, `CR1`, `LANEX`, `MPLLA`, `MPLLB`) and on repeated field spellings.
- The authoritative source for the numeric masks and shifts is the hardware register database or generator input, not visible in this chunk.

## Risks And Invariants

- The chunk is not self-contained. It begins inside `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR4` with only masks visible, and it ends inside `DPCSSYS_CR1_LANEX_DIG_ANA_SIGDET_OVRD_OUT_2` with only early shift definitions visible.
- The file is generated and highly repetitive. A mistaken manual edit or bad generator row could compile cleanly while programming the wrong hardware bit.
- Several fields have similar names across MPLLA/MPLLB and TX/RX blocks. Cross-instance copy mistakes are hard to detect from C type checking because every macro is just an integer constant.
- Many fields are override-enable pairs, self-clear pulses, acknowledgement/status bits, or calibration controls. Incorrect masks can leave hardware in forced override mode, fail to clear a pulse, poll the wrong status bit, or corrupt calibration state.
- Reserved masks are explicitly defined throughout. Callers must preserve reserved bits when doing read/modify/write sequences unless hardware documentation says otherwise.
- The `L` suffix and hexadecimal widths should be preserved. Register helper expressions likely expect these constants to behave as C integer mask literals compatible with 32-bit MMIO values.
- Some field names appear to preserve generated spelling, such as `ctr_rc_fiter` and `ctr_upll_tunning`. Renaming to "fix" spelling would break consumers that use the generated identifiers.

## Unresolved Cross-Chunk References

- Lines before 40610 contain the `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR4` comment and shift definitions plus earlier MPLLA analog groups.
- Lines after 42973 continue `DPCSSYS_CR1_LANEX_DIG_ANA_SIGDET_OVRD_OUT_2`, including the remaining shifts and all masks for that register, followed by later analog TX/RX override definitions.
- Register address definitions corresponding to these field macros are outside this chunk and must be consulted to map each field group to an MMIO offset.
- The consuming AMDGPU link/display code that sequences MPLL power-up, rtune, TX/RX P-states, CDR/VCO calibration, adaptation, DCC, signal detect, and analog overrides is outside this source range.
- The generator inputs or hardware register specification needed to independently validate the bit layouts are not present in the visible chunk.
