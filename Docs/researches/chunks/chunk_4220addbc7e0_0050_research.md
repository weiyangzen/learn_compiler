# Chunk Research: chunk_4220addbc7e0_0050

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 120164-122580

## Scope

This chunk is a generated-style section of the DCN 4.1.0 shift/mask header. It exports preprocessor constants for bit offsets and bit masks of `DPCSSYS_CR2` PHY/display-port clock-system registers. There are no functions, structs, enums, storage objects, inline helpers, executable statements, or conditional compilation blocks in this requested line range.

The visible range contains 2,165 `#define` lines and 252 register comment markers. It is almost entirely paired `__SHIFT` and `_MASK` constants; within this exact chunk there are 1,083 shift constants and 1,082 mask constants because the final register begins at line 122579 and only its first shift definition is visible before the chunk ends.

The chunk begins with the tail of `DPCSSYS_CR2_RAWAONLANE3` digital DCC, MPLL, signal-detect, firmware, lane-mode, and TX/RX DCC register fields. It then covers a large generic `DPCSSYS_CR2_RAWAONLANEX` lane template for RX adaptation/calibration, TX/RX DCC, signal detection, overrides, and common calibration state. The middle and later sections cover `DPCSSYS_CR2_SUPX` supervisor, MPLLA/MPLLB, analog, RTUNE, bandgap, clock/reset, and power-control field maps. The final section starts `DPCSSYS_CR2_LANEX` ASIC-facing lane, TX, and RX override/input/output fields and ends immediately after `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT__TX_ACK__SHIFT`.

## APIs And Data Defined

The exported API is the macro naming convention:

- `DPCSSYS_CR2_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`: bit offset for a hardware register field.
- `DPCSSYS_CR2_<BLOCK>_<REGISTER>__<FIELD>_MASK`: bit mask for the same field.
- Register comment markers such as `//DPCSSYS_CR2_SUPX_DIG_MPLLA_OVRD_IN_0` group generated field macros by hardware register.

Major register families visible in this chunk:

- `RAWAONLANE3` tail registers: TX DCC bank data/control/config, MPLL bandgap control, signal-detect override/input, firmware memory/adaptation/calibration config, lane transceiver mode override/input, RX signal-detect filter counters/hold, and TX/RX DCC AC-cap bypass fields.
- `RAWAONLANEX` RX adaptation and calibration fields: AFE/CTLE IDAC offsets, IQ/adaptation FOM, DFE phase/data/bypass/error offsets, even/odd reference levels, phase-adjust tables, MPLLA/MPLLB coarse tune, init power-up done, ATT/VGA/CTLE/DFE tap adaptation values, slicer control, common MPLL/RCAL status, generic adaptation control words, and MPLL disable flags.
- `RAWAONLANEX` fast/control/override fields: `FAST_FLAGS` and `FAST_FLAGS_2` expose fast/skip controls for RX startup, adaptation, AFE/DFE/bypass/reference/IQ calibration, supervisor, TX common mode/RX detect, RX power/VCO, continuous calibration/adaptation, DCC, VPHUD/VREF, RTUNE skip, and signal-detect calibration. TX/RX disable overrides, LOS masking, signal-detect filter control, RX PMA SQ/VREF/termination/signal-detect overrides, RX signal-detect calibration/code, VREFGEN enable, calibration code readbacks, and RX DCC ICM/IDF/QCM/QDF code pairs are also defined.
- `SUPX` digital PLL and clock fields: ID code halves, reference clock override, MPLLA/MPLLB div-clock and HDMI-clock overrides, MPLLA/MPLLB enable/divider/multiplier/SSC/PMIX/FRACN/clock-sync overrides, SSC peak/stepsize fragments, fractional quotient/remainder/denominator values, charge-pump override fields, supervisor override input/output, prescaler controls, level overrides, ASIC input mirrors, bandgap enable, PMA version ID, and PLL charge-pump ASIC inputs.
- `SUPX` analog PLL and supervisor fields: prescaler control, RTUNE analog control, bandgap controls, switch/power measurement, pre-regulator controls, VREFGEN force/probe, many paired MPLLA/MPLLB analog misc/override/ATB/control registers, VREG, output clock, lock, CP/PFD/divider/SPO/DAC/PMIX controls, and analog output override/status fields.
- `SUPX` MPLL power-control fields: nearly symmetric MPLLA/MPLLB `MPLL_PWR_CTL` override, status, DAC max range, lock/stable timers, gearshift/preset timers, PCLK stable/disconnect timers, calibration override, analog DAC output, and SSC spread-type fields.
- `SUPX` clock/reset and RTUNE fields: bandgap and reference power-up timers, VPHUD reference controls, RTUNE enable/fast/calibration config, RTUNE status, RX/TXDN/TXUP set values and status, RTUNE timing counters, and TX calibration codes.
- `LANEX` ASIC-facing lane/TX/RX fields: lane loopback override/input, TX override groups for request/P-state/rate/width/MPLLB select/data enable, nyquist/disable/beacon/main cursor/async drive/VREG bypass, pre/post cursor and HDMI mode, clock ready/RX detect/invert/LPD/DC-coupling/FIFO/MPHY controls, reset/IBOOST/RBOOST/transceiver mode/DCC bypass, TX ACK output, RX override groups for request/data/P-state/rate/width, CDR load/VCO/load, track/SSC/align/clock-shift/disable, LPD/invert/adaptation/termination/DCC bypass, reset/IQ phase adjust, EQ ATT/AFE/CTLE/DFE controls, RX ACK/adaptation/asynchronous/SQ weakkeep output, and ASIC TX input mirrors.

Most registers in this section are 16-bit field maps. Many fields are single-bit enables, overrides, status bits, or reserved ranges. Multi-bit fields encode values such as PLL multipliers/dividers, SSC peak/stepsize fragments, charge-pump proportional/integral controls, reference/level settings, DFE/CTLE/VGA/adaptation values, RX/TX rate and width, cursor levels, RTUNE set/status values, timing counters, analog control codes, and debug/test bus selections.

## Control Flow

There is no runtime control flow in this chunk. The header has no executable branches, loops, helper macro bodies, include decisions, or register access sequencing in the requested range.

The only ordering is register-map order:

1. Finish `RAWAONLANE3` lane-local always-on digital field definitions for DCC, MPLL, signal detect, firmware config, transceiver mode, and RX/TX DCC bypass.
2. Define the lane-generic `RAWAONLANEX` adaptation, calibration, fast-path, common calibration, override, signal-detect, DCC, firmware, and mode fields.
3. Define `SUPX` supervisor digital fields for reference clocks, MPLLA/MPLLB programming, PLL spread spectrum/fractional/charge pump parameters, override/ASIC input mirrors, and level/prescaler state.
4. Define `SUPX` analog and PLL power-control fields for bandgap, RTUNE, VREF/pre-regulators, MPLLA/MPLLB analog controls, MPLL power state, timers, calibration, and spread-type controls.
5. Define `SUPX` clock/reset and RTUNE timing/status/calibration fields.
6. Start `LANEX` ASIC-facing lane/TX/RX override and input/output field maps, ending in the first field of `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT`.

Runtime sequencing, MMIO addressing, polling, reset delays, write-one-to-clear behavior, and legal programming order are external to this header and live in AMDGPU/DCN display code plus the generated offset headers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate software state, acquire locks, or emit code by itself.

The constants indirectly affect hardware state when consumers combine them with register offsets and register access helpers. The represented hardware surfaces can control or observe:

- RX adaptation and calibration state, including AFE/CTLE/VGA/DFE values, phase/IQ adjustment, slicer control, DCC calibration codes, adaptation completion, FOM, and signal-detect calibration.
- Lane override paths for TX/RX disable, reset, request, data enable, low-power detect, inversion, rate, width, transceiver mode, termination, DCC AC-cap bypass, loopback, and ACK/status outputs.
- Supervisor PLL configuration for MPLLA/MPLLB enable, divider, multiplier, SSC, FRACN, charge-pump, PMIX, clock-sync, HDMI/div clocks, output enables, reset, calibration, lock state, timers, and analog DAC/status values.
- Bandgap, reference clock, VPHUD, VREF, RTUNE, prescaler, and analog test/measurement controls.
- Fast-path and skip controls that can bypass or accelerate RX/TX calibration and power-up sequences.

Incorrect masks or shifts in this range would usually compile if macro names still exist, but consumers could write or read the wrong bit field. The likely failure modes are misprogrammed PLLs, failed link bring-up, stuck signal-detect or RTUNE handshakes, broken lane power/reset sequencing, incorrect adaptation values, or accidental writes into reserved fields.

## Dependencies

Visible and inferred dependencies:

- This header supplies field layout only. Corresponding `DPCSSYS_CR2_*` register address macros are expected in a sibling generated offset header for DCN 4.1.0, typically `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`.
- AMD display/register access code depends on the generated split between offset macros and shift/mask macros. Consumers generally use these constants with DCN register helpers that compose read-modify-write values from `<FIELD>__SHIFT` and `<FIELD>_MASK`.
- The repeated MPLLA/MPLLB and override/value-enable patterns imply a register database generator and hardware specification as external dependencies. The source shows bit positions and masks but not reset values, access type, write-one-to-clear semantics, timing requirements, or legal value ranges beyond field width.
- Cross-lane consistency depends on adjacent generated sections for lane-specific `RAWAONLANE0-3`, generic `RAWAONLANEX`, and later `LANEX` fields. This chunk cannot verify the full replicated map by itself.
- Many fields interact with physical link-training, PLL, calibration, RTUNE, and analog control flows implemented elsewhere in the AMDGPU/DCN driver stack.

## Risks And Invariants

- Boundary risk: line 120164 begins at a complete register comment for `DPCSSYS_CR2_RAWAONLANE3_DIG_TX_DCC_BANK_DATA`, but the broader `RAWAONLANE3` section started in an earlier chunk. Earlier lane3 RX/TX fields are outside this range.
- Boundary risk: line 122580 ends immediately after `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT__TX_ACK__SHIFT`; the matching `TX_ACK_MASK` and any following fields continue in the next chunk.
- The generated invariant is that each non-boundary field should have a compatible `__SHIFT` and `_MASK` constant. This exact chunk has one more shift than mask because the final register is split by the chunk boundary.
- `OVRD_VAL` and `OVRD_EN` fields usually appear in pairs. Confusing value and enable bits can silently leave hardware in normal mode or force an unintended override.
- Many MPLLA/MPLLB register sets are mirrored with only the `A`/`B` suffix changed. Copy/paste or generator drift could target the wrong PLL instance while preserving plausible names and widths.
- Reserved fields are explicitly defined with masks. Consumer read-modify-write paths should preserve reserved bits unless the hardware programming model explicitly allows full-register writes.
- Fast/skip controls and PLL/RTUNE/analog override controls are high-risk hardware knobs; an incorrect field selection could bypass calibration, shorten required waits, force clocks/resets, or destabilize link bring-up.
- Multi-bit fields such as PLL multipliers/dividers, SSC peak/stepsize, charge-pump values, RTUNE codes, cursor levels, EQ/adaptation values, rate, width, and timing counters require callers to range-check values before shifting. These macros do not enforce valid values.
- Similar names such as `ASIC_IN`, `OVRD_IN`, `OVRD_OUT`, `STAT`, `SET_VAL`, and `*_CODE` indicate different data directions and semantics. The macros do not encode whether a register is read-only, write-only, sticky, or write-one-to-clear.

## Unresolved Cross-Chunk References

- Earlier `DPCSSYS_CR2_RAWAONLANE3` lane fields are outside this chunk, so this report only covers the tail of that lane-specific generated block.
- The complete `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT` definition continues after line 122580, including at least the matching mask for `TX_ACK`.
- Later `LANEX` ASIC TX/RX output/input fields after `TX_ASIC_OUT` are outside this range.
- Register offsets, base addresses, instance selection, and include guards are not visible in this chunk.
- Hardware access semantics, reset values, required programming sequences, and legal encoded values must be resolved from generated offset metadata, hardware register documentation, and consumer driver code outside this line range.
