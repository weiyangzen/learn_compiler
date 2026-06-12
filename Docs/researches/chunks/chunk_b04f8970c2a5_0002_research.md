# Chunk Research: chunk_b04f8970c2a5_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h`
Line range: 4615-8565

## Scope

This chunk is a generated-style AMD BIF 5.0 register bitfield header segment. It contains 3,951 `#define` entries: 1,976 `*_MASK` macros and 1,975 `*__SHIFT` macros. There are no functions, structs, enums, inline helpers, includes, or executable statements in this range.

The slice starts in the PB0 PLL LC status-override area and ends in the middle of PB1 TX lane 14 override definitions. Most definitions appear as paired macros where the field name has a mask macro and a shift macro:

`<REGISTER>__<FIELD>_MASK`
`<REGISTER>__<FIELD>__SHIFT`

These macros are compile-time API constants used by other AMDGPU/BIF code to compose, extract, or update 32-bit MMIO register fields.

## API Surface

The exported API is entirely preprocessor symbols for BIF 5.0 register fields. The main register families visible in this chunk are:

- `PB0_PLL_LC2_SCI_STAT_OVRD_REG0` and `PB0_PLL_LC3_SCI_STAT_OVRD_REG0`: PLL LC power status override fields for PB0 LC2/LC3.
- `PB0_RX_GLB_CTRL_REG0` through `PB0_RX_GLB_CTRL_REG8`: global PB0 RX adaptation, CDR, DFE, LEQ, FOM, DLL, DCLK, frontend power, and L0/L0s/L1 timing controls.
- `PB0_RX_GLB_SCI_STAT_OVRD_REG0`, `PB0_RX_GLB_OVRD_REG0`, and `PB0_RX_GLB_OVRD_REG1`: PB0 RX SCI update-ignore fields and direct override value/enable pairs for RX adaptation, resets, clocks, DLL, frontend, idle-detect, auxiliary power, and FOM/tracking controls.
- `PB0_RX_LANE0` through `PB0_RX_LANE15`: per-lane RX control and SCI status override fields, including backup bits, analog debug select, BSCAN enable, power scaling override, electrical-idle detector enable, idle threshold, RX power, ELECIDLEDETEN, REQUESTTRK, ENABLEFOM, REQUESTFOM, and RESPONSEMODE.
- `PB0_TX_GLB_CTRL_REG0`, `PB0_TX_GLB_LANE_SKEW_CTRL`, `PB0_TX_GLB_SCI_STAT_OVRD_REG0`, `PB0_TX_GLB_COEFF_ACCEPT_TABLE_REG0` through `REG3`, and `PB0_TX_GLB_OVRD_REG0` through `REG4`: PB0 TX global timing, lane skew, SCI override, coefficient accept table, clock/power/data override, and training/coefficient control fields.
- `PB0_TX_LANE0` through `PB0_TX_LANE15`: per-lane TX control, override, and SCI status override fields for DISPCLK mode, data inversion, swing boost, PRBS debug, DCLK/data/driver/frontend power overrides, TX power, margin, deemphasis, coefficient ID, and coefficient value.
- `PB1_GLB_CTRL_REG0` through `PB1_GLB_CTRL_REG5`, `PB1_GLB_SCI_STAT_OVRD_REG0` through `REG4`, and `PB1_GLB_OVRD_REG0` through `REG2`: PB1 global control/status/override fields including PHY reset, lane enable, PLL routing, rate-change, PWRGOOD, RX detect, pipe reset, force-coefficient-update, and per-lane SCI status override values.
- `PB1_HW_DEBUG`: 32 debug bus field pairs named `HW_00_DEBUG` through `HW_31_DEBUG`.
- `PB1_STRAP_GLB_REG0` through `REG2`, `PB1_STRAP_TX_REG0`, `PB1_STRAP_RX_REG0` through `REG1`, `PB1_STRAP_PLL_REG0`, and `PB1_STRAP_PIN_REG0`: PB1 strap-derived reset/default configuration fields for quick simulation, DFT, PLL, lane reversal, RX/TX tuning, power-good override, spread spectrum, TX deemphasis/swing, RX adaptation, and pin-derived lane-width settings.
- `PB1_DFT_JIT_INJ_REG0` through `REG2`, `PB1_DFT_DEBUG_CTRL_REG0`, and `PB1_DFT_JIT_INJ_STAT_REG0`: PB1 design-for-test jitter injection controls, debug selector, and injection status fields.
- `PB1_PLL_RO_GLB_CTRL_REG0`, `PB1_PLL_RO0_CTRL_REG0`, `PB1_PLL_RO0_OVRD_REG0` through `REG1`, and `PB1_PLL_RO0` through `PB1_PLL_RO3_SCI_STAT_OVRD_REG0`: PB1 ring-oscillator PLL global, control, override, and power/status fields.
- `PB1_PLL_LC0_CTRL_REG0`, `PB1_PLL_LC0_OVRD_REG0` through `REG1`, and `PB1_PLL_LC0` through `PB1_PLL_LC3_SCI_STAT_OVRD_REG0`: PB1 LC PLL control, override, and power/status fields.
- `PB1_RX_GLB_*`, `PB1_RX_LANE0` through `PB1_RX_LANE15`, `PB1_TX_GLB_*`, and `PB1_TX_LANE0` through partial `PB1_TX_LANE14_OVRD_REG0`: PB1 mirrors the PB0 RX/TX global and lane-level macro structure for the second PHY block.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is in downstream users that include this header and use these constants with register access helpers, usually following patterns such as:

- mask and shift a value before writing a field;
- mask and shift a register read to extract a field;
- combine multiple field values into a single 32-bit register write;
- set an `*_OVRD_EN` bit with the matching `*_OVRD_VAL` field to force hardware behavior.

Within this chunk, the ordering is significant as register-documentation structure rather than C execution order. It follows hardware block order: remaining PB0 PLL status, PB0 RX global/lane, PB0 TX global/lane, PB1 global/strap/DFT/PLL, PB1 RX global/lane, then PB1 TX global/lane.

## State Model

The macros describe hardware state fields, not software-owned state. The important state domains visible here are:

- RX adaptation state: GEN1/GEN2/GEN3 adaptation modes, reset modes, CDR gains/timing, LEQ/DFE/FOM timing and bypass controls, DLL lock timing, DCLK gating, auxiliary/frontend/idle-detect power behavior.
- RX per-lane status/override state: lane-specific power states and SCI-facing signals for tracking, FOM, electrical idle, and response mode.
- TX global training state: TX driver assertion/deassertion delays, repeater reset settings by generation, lane skew control, coefficient rounding, coefficient accept tables, and coefficient update/training handshake fields.
- TX per-lane state: per-lane power, data enable, frontend/driver power, margin, deemphasis, and coefficient state.
- PB1 global PHY state: reset, lane enable, PLL selection/routing, power-good, RX detect, pipe reset, rate change, and SCI status override values.
- Strap/default state: PB1 reset-time configuration fields that may seed runtime register defaults or hardware behavior before driver programming.
- PLL state: RO and LC PLL configuration, power, VCO tuning, reference clock, and SCI status override fields.
- DFT/debug state: PB1 hardware debug outputs and jitter-injection controls/status.

The repeated lane macros encode one lane index into both the register name and field suffix. Consumers that generate register names or build tables must keep the lane suffix aligned with the selected register address.

## Dependencies

This chunk depends on the containing header guard and license prologue outside the requested range. It also depends on companion BIF 5.0 register address headers that define the corresponding register offsets; this file only gives masks and shifts.

Downstream users are expected to supply:

- MMIO/register read-modify-write helpers;
- field composition/extraction helpers or local bit operations;
- the matching `bif_5_0` register offset definitions;
- ASIC-specific knowledge about valid field values, sequencing, and which PB0/PB1 lanes physically exist on a given device.

The PB0/PB1 RX and TX definitions are structurally mirrored. That symmetry is a dependency for any table-driven code that tries to share logic between PHY blocks, but it is not enforced by C types.

## Risks

- Off-by-one chunk boundaries: line 4615 starts at `PB0_PLL_LC2_SCI_STAT_OVRD_REG0`; earlier LC0/LC1 and PB0 LC0 override definitions are outside this chunk. Line 8565 ends before the complete PB1 TX lane 14 override/status block and before lane 15 definitions.
- Macro naming is the ABI. Typos or generator quirks cannot be caught by the compiler unless a consumer references the missing exact symbol. Notably, `PB1_STRAP_GLB_REG0__STRAP_RX_TRK_MODE_0__MASK` and `PB1_STRAP_GLB_REG0__STRAP_RX_TRK_MODE_0___SHIFT` use an unusual underscore pattern compared with most `*_MASK`/`*__SHIFT` pairs.
- The macros carry raw masks only; they do not validate that a shifted value fits in the field. Callers must mask or range-check values before composing writes.
- Many fields are hardware override enables paired with override values. Setting an enable bit without the intended value, or writing stale values while enabling overrides, can force PHY power, reset, clock, training, or status behavior.
- Per-generation RX fields use compact adjacent bit ranges for GEN1/GEN2/GEN3. Mixing generation-specific masks or shifts can silently program the wrong speed profile.
- Per-lane definitions are repetitive and easy to index incorrectly. A lane-number mismatch between address selection and macro suffix would compile but target the wrong field semantics.
- Strap, DFT, PLL, and debug fields may be unsafe to alter after initialization unless the hardware programming sequence allows it. This header provides no sequencing rules.

## Unresolved Cross-Chunk References

- The containing header guard and the beginning of `bif_5_0_sh_mask.h` are outside this chunk.
- Earlier PB0 definitions before line 4615 include the start of the PB0 PLL LC section, including LC0/LC1 SCI status override fields and LC0 control/override fields.
- Later lines after 8565 complete `PB1_TX_LANE14_OVRD_REG0`, add `PB1_TX_LANE14_SCI_STAT_OVRD_REG0`, and continue with `PB1_TX_LANE15` and any remaining BIF mask definitions.
- Register offset definitions are not present in this file slice and must be correlated with the companion BIF 5.0 offset header.
- Field value enumerations, legal programming sequences, and hardware-generation constraints are not encoded here; they must be recovered from downstream driver usage or hardware documentation.
