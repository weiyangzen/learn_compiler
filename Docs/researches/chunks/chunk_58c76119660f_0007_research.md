# Chunk Research: chunk_58c76119660f_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 14656-17095

## Scope

This chunk is a generated-style AMD DPCS 3.1.4 register bitfield header section. It defines preprocessor constants for register field shifts and masks, mostly for 16-bit register fields. There are no C functions, structs, enums, inline helpers, branches, or runtime storage declarations in this range. The exported API surface is the macro namespace itself: `DPCSSYS_CR0_*` lane/register bitfield constants and the beginning of `DPCSSYS_CR1_SUP_*` constants.

The chunk begins in the middle of the `DPCSSYS_CR0_LANEX_DIG_TX_PWRCTL_TX_PSTATE_P0S` register definition, then covers many complete CR0 lane digital/analog/raw-lane register families, and ends inside the early CR1 SUP register block at `DPCSSYS_CR1_SUP_DIG_MPLLB_HDMI_CLK_OVRD_IN`.

## API Surface

The API consists of paired macro constants:

- `...__FIELD__SHIFT` gives the bit offset for a field.
- `...__FIELD_MASK` gives the already-shifted bit mask, usually with an `L` suffix.
- Comment-only register headings such as `//DPCSSYS_CR0_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0` group the field macros by hardware register.
- `RESERVED_*` and `NC*` fields document unused or non-connected bits that must normally be preserved when composing register writes.

Major register families visible in this chunk:

- CR0 TX power/control fields: TX P-states P1/P2, residual P0S tail, TX power-up timing, DCC CR bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT pattern/error injection controls.
- CR0 RX power/calibration fields: RX P-states P0/P0S/P1/P2, RX power-up timing, RX VCO calibration control/timing/status, XAUI comma mask, RX LBERT control/error count, CDR controls/status, DPLL frequency and bounds.
- CR0 RX adaptation/statistics fields: adaptation configuration `ADPT_CFG_0` through `ADPT_CFG_9`, adaptation resets, ATT/VGA/CTLE/DFE status, DFE data/error VDAC offsets, slicer controls, DAC selector registers, CR bank address/data, pattern match controls, statistic/correlation controls and counters.
- CR0 MPHY and analog fields: RX PWM/termination controls, TX analog override outputs, TX termination code and clock override, TX EQ override outputs, RX control/power/VCO/calibration/AFE/scope/slicer/IQ/signal-update controls, analog status, RX termination, MPHY override, signal detect override, and TX DCC DAC override fields.
- CR0 raw lane PCS/PMA/FSM/IRQ fields: PCS transmit/receive override and PCS-facing input/output registers, RX adaptation acknowledgement/FOM/direct TX EQ request registers, lane-number/reserved registers, ATE override registers, TX/RX termination controls, RX phase-2 calibration, FSM override/status/fast-mode flags, IRQ status/clear/mask registers, PMA lane/supervisor/TX/RX/MPHY/adaptation register bridges, and TX/RX control status/override registers.
- CR1 SUP fields at the end: reference-clock override, MPLLA/MPLLB divider clock override, and MPLLA/MPLLB HDMI clock override.

## Control Flow

There is no executable control flow. The implied control model belongs to downstream register access code:

- Callers combine masks and shifts to insert or extract bitfield values from hardware registers.
- Power-state and power-up timing registers encode sequences that hardware FSMs consume for TX and RX power transitions.
- Override registers use paired value/enable fields. A typical caller must program the value field and assert the matching override-enable field to take control away from hardware defaults.
- Status and IRQ registers expose hardware state transitions, while matching `_CLR` registers expose write paths for clearing latched IRQ state.
- CR bank address/data registers imply indirect register access patterns, but the read/write sequencing is not present in this header chunk.

## State Model

The macros name hardware state rather than software state. The chunk exposes these state categories:

- TX P-state state bits: analog reference generator, VCM hold, clocks, reset, serializer, digital clock, data enable, RX detection allowance, VBOOST allowance, and DCC compensation calibration enable.
- RX P-state state bits: AFE enable, clock regulator/clock enable, DESER/CDR enable, VCO frequency/calibration reset, continuous calibration enable, and digital clock enable.
- Calibration and timing state: TX/RX wait intervals, VCO counters, DPLL frequencies, DCC DAC control/range/select/ack, calibration done bits, and fast-calibration flags.
- Adaptation state: CTLE/VGA/ATT/DFE thresholds and step sizes, adaptation starts/resets, adaptation completion flags, slicer levels, and adapted code readbacks.
- Analog override state: many `*_OVRD_VAL` plus `*_OVRD_EN` pairs for TX, RX, AFE, VCO, signal detect, termination, MPHY, DCC, and loopback-oriented settings.
- PCS/PMA bridge state: PCS-side TX/RX request/reset/rate/width/P-state/MPLL/lane mode values and PMA-side TX/RX/supervisor/lane RTUNE values.
- FSM state: jump address/enable/start/override/break controls, monitor state, command-ready and ALU condition bits, lock bits, fast-mode selectors, and common-calibration status.
- IRQ state: RX/TX reset/request/rate/P-state/adapt/phase-cal/lane-mode/loopback/DCC-on-demand IRQ bits, clear bits, and interrupt mask bits.

## Dependencies and Integration

This header depends only on the C preprocessor and the surrounding AMD register-header convention. The actual register addresses are expected to be declared in the corresponding offset/header files or earlier/later sections of this same generated header set. Consumers are likely AMDGPU display or PHY/DPCS bring-up code that uses register accessor macros to read-modify-write the fields defined here.

Important integration expectations:

- These masks must match the register address macros with the same base register names. A shift/mask mismatch can silently write the wrong hardware bit.
- Register access code must know whether each register is direct, indirect, CR-bank-addressed, read-only, write-only, write-one-to-clear, or self-clearing; this chunk only names fields and does not encode access semantics.
- Reserved masks appear throughout. Downstream code should preserve reserved fields during read-modify-write unless hardware documentation explicitly says otherwise.
- Repeated patterns across CR0 raw PCS and ATE registers indicate parallel normal/test paths. Code that supports test/ATE modes must avoid confusing normal PCS override bits with ATE override bits that have similar field names but different bit positions.
- The final CR1 SUP macros indicate a cross-address-block transition from `dpcssys_cr0_*` to `dpcssys_cr1_rdpcstxcrind`; merge-level research must connect this chunk to the following chunk for the rest of CR1 SUP coverage.

## Risks

- The chunk starts after the beginning of `TX_PSTATE_P0S`, so the complete P0S bitfield contract is split across chunks. Any per-register summary built only from this chunk would miss earlier P0S fields.
- The chunk ends mid-CR1 SUP block after `MPLLB_HDMI_CLK_OVRD_IN` begins. The complete CR1 SUP API continues outside this chunk.
- Many fields have nearly identical names with `_OVRD_VAL`, `_OVRD_EN`, `_PCS_IN`, `_PCS_OUT`, `_PMA_IN`, `_OVRD_OUT`, normal, and ATE variants. Manual use is error-prone without strict register-name matching.
- A large number of reserved masks are exposed. Treating these as writable feature bits would risk undefined PHY behavior.
- Some fields imply self-clearing clocks or enables, such as DAC control, AFE update, phase adjust, and termination clock self-clear-disable bits. This header does not say which values are pulses versus persistent state.
- IRQ clear registers are adjacent to IRQ status registers and use similarly named single-bit fields. Confusing status and clear masks can drop interrupts or fail to clear them.
- The CR bank address/data fields are raw 16-bit windows. Higher-level code must provide ordering, locking, and target-bank selection; this chunk does not expose those safety rules.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `DPCSSYS_CR0_LANEX_DIG_TX_PWRCTL_TX_PSTATE_P0S`; only its final fields are visible here.
- Earlier chunks likely define the register address offsets for these `*_SH_MASK` names or parallel non-mask headers. This chunk alone does not identify hardware addresses.
- Later chunks continue `DPCSSYS_CR1_SUP_DIG_MPLLB_HDMI_CLK_OVRD_IN` and likely the rest of CR1 supervisor, PLL, and lane definitions.
- Whole-file synthesis should verify whether every comment-only register heading has address definitions elsewhere, especially headings in this chunk that have no field macros or only reserved/NC fields.
