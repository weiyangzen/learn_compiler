# Chunk Research: chunk_8f29a01cf59d_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 66778-69134

## Scope

This chunk is a generated DPCS 4.2.0 shift/mask header slice for DPCSSYS CR3 lane register fields. It contains only preprocessor constants and register-block comments. There are no functions, structs, enums, conditionals, includes, or executable statements in this range.

The range starts in the middle of `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_ASIC_IN_0`, after its `__SHIFT` definitions and first masks, then continues through the rest of lane 1 digital/ASIC/TX/RX power, RX calibration/adaptation/statistics, digital-to-analog override, and analog TX/RX direct-control fields. It then begins lane 2, covering lane override, ASIC TX/RX override and actual-signal fields, ASIC output/OCLA fields, `TX_PSTATE_P0`, and the first visible masks of `TX_PSTATE_P0S`. The slice has 2,357 lines, 2,142 visible `#define` lines, 1,070 visible `__SHIFT` macros, 1,072 visible `_MASK` macros, and 215 visible register comments. The shift/mask count mismatch is expected because both boundaries cut through register definitions.

## APIs And Data Defined

- The API surface is generated C macros named `DPCSSYS_CR3_LANE[1|2]_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR3_LANE[1|2]_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros encode bit positions. `_MASK` macros encode the corresponding bit masks inside 16-bit register words, usually as long integer hex literals such as `0x00000001L`, `0x00000FFFL`, or `0x0000FFFFL`.
- The chunk defines field metadata only. It does not define the MMIO offsets, register base addresses, access helpers, or legal field values.
- Lane 1 visible groups include ASIC RX input tail, RX EQ and CDR/VCO fields, ASIC output status, RX/TX override plumbing, OCLA, TX power states and timing, TX DCC DAC controls, TX clock alignment and LBERT, RX power states and timing, RX VCO calibration, RX CDR/DPLL, RX adaptation, RX statistics, MPHY PWM/termination, digital analog override outputs, analog status, analog TX direct controls, and analog RX direct controls.
- Lane 2 visible groups include ASIC lane override, TX override inputs 0-5 and outputs, RX override inputs 0-6 and output, lane/TX/RX ASIC actual inputs and outputs, RX EQ/CDR/VCO fields, OCLA, `TX_PWRCTL_TX_PSTATE_P0`, and the partial `TX_PWRCTL_TX_PSTATE_P0S` block.

Important visible field families include:

- Request/acknowledge and status fields: `REQ`, `ACK`, `VALID`, `TX_ACK`, `EN_TX_ACK`, `DETRX_RESULT`, adaptation `ASM1_DONE` flags, VCO calibration done/status flags, statistic sample done flags, and DCC DAC `REQ`/`ACK`.
- Override enable/value pairs for TX/RX request, pstate, rate, width, data enable, reset, detect RX request, invert, low-power detect, DC coupling, PMA extended FIFO, MPHY mode, HDMI mode, DCC bypass, RX VCO tune, RX EQ, PWM, termination, analog power, signal detect, and TX/RX analog controls.
- TX power-state fields for P0/P0S/P1/P2 on lane 1 and P0 plus partial P0S on lane 2. These cover refgen, VCM hold, analog clocks, word clock, reset, serial enable, digital clock, data enable, RX detect allowance, VBOOST allowance where present, and DCC compensation calibration.
- RX power-state fields for lane 1 P0/P0S/P1/P2, including AFE enable, clock regulator, clock enable, deserializer, CDR, VCO frequency/calibration reset, continuous calibration, and digital clock enable.
- Calibration and tuning fields for TX DCC DAC control/range/selection, RX VCO calibration counters and tuning, RX DPLL frequency bounds, RX adaptation thresholds/mu values/status codes, DAC offsets/selectors, slicer controls, statistic counters, and analog calibration/ATB measurement controls.

## Control Flow

There is no direct control flow in this chunk. All behavior is indirect through code that includes this header and uses the macros with the matching offset header and register access helpers.

The implied consuming flow is:

1. A DPCS 4.2.0 AMD display/PHY source includes this shift/mask header with `dpcs_4_2_0_offset.h`.
2. Register helper macros paste register and field names to find a field's `__SHIFT` and `_MASK` constants.
3. Write paths shift field values, apply masks, and update MMIO registers.
4. Read paths mask and shift register values to recover hardware state.

The macro groups imply hardware sequencing but do not implement it here: TX/RX pstate transitions, DCC DAC request/ack handshakes, VCO calibration reset/run/poll flows, CDR/DPLL programming, RX adaptation reset/start/status collection, statistic sampling and counter stop flows, self-clearing pulse control, and override-enable/value programming.

## State And Data Effects

- This header slice has no mutable software state and performs no I/O by itself.
- Consumers use the constants to alter DPCSSYS CR3 lane hardware state through MMIO writes.
- Fields ending in `_OVRD_EN`, `_OVRD`, or containing override-style names are gates or override values. Value fields generally have no intended effect unless the paired override-enable bit is also programmed.
- `REQ`, `ACK`, `START`, `STOP`, `RESET`, `DONE`, `VALID`, `*_CLK`, and `*_SELF_CLEAR_DISABLE` fields represent command/status or pulse-style protocols. The header exposes bit positions but not required ordering, wait conditions, or timeout policy.
- Multi-bit values include pstate, rate, width, TX cursor/EQ fields, VCO load/tune counters, DPLL frequency fields, CTLE/VGA/DFE adaptation codes, DAC selectors, statistic counters, and timing windows. These must not be treated as booleans by consumers.
- Several logical values are split across fields or registers, for example RX reference load low/high bits, TX VCM hold and VBOOST timing pieces, TX EQ leg controls, RX DFE tap status families, statistics pattern/mask components, and analog measurement selectors.

## Dependencies

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`, is required to map these field layouts to register addresses.
- Consumers depend on AMD DRM display register helper conventions that combine register offsets with generated shift/mask macros.
- The file is generated register metadata; the authoritative register database or generator is outside this chunk.
- Correct use depends on hardware sequencing knowledge not present in the header, especially for TX/RX power transitions, VCO calibration, DCC DAC programming, adaptation engines, statistics capture, signal-detect calibration, and analog override paths.
- Lane 1 and lane 2 layouts visibly mirror each other for many ASIC and power-control registers. Consumers or generators may rely on lane-substitution patterns, but this chunk does not define such abstraction.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit mask or shift error can misprogram PHY power, clocks, reset, link training, equalization, DCC compensation, signal detect, calibration, or debug/statistics paths.
- Macro names are part of the source API. Token-pasting users require exact spelling, including lane number and hardware spellings such as `OVRD`, `ADPT`, `PTTRN`, `TRESH`, `DETRX`, and `OCLA`.
- Complete fields should have consistent `__SHIFT` and `_MASK` definitions, but validation must account for this chunk starting and ending in partial registers.
- Reserved, `NC*`, and `RSVD*` fields are explicitly masked. Consumers should preserve them during read-modify-write unless the hardware contract says a write is allowed.
- Override value bits and override enable bits are adjacent in many registers. Setting one without the other, or masking the wrong one, can make a write ineffective or force unintended analog behavior.
- Handshake and pulse fields need external sequencing. This header does not enforce waiting for `ACK`, `DONE`, `VALID`, statistic completion, or self-clearing pulse behavior.
- Cross-lane copy mistakes are plausible because lane 1 and lane 2 macros are highly repetitive. Using the wrong lane macro with a matching-looking register family could silently target the wrong field layout when paired with offsets.

## Unresolved Cross-Chunk References

- Lines before 66778 contain the comment, all visible `__SHIFT` definitions, and early masks for `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_ASIC_IN_0`; this chunk only sees the mask tail beginning at `LPD_MASK`.
- Lines after 69134 contain the remaining masks for `DPCSSYS_CR3_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0S` and then later lane 2 power-control blocks.
- Register offsets and address-map placement are outside this chunk in the companion offset header.
- Driver code that consumes these macros is outside this chunk, so actual runtime flows, default values, legal field encodings, polling timeouts, and error handling cannot be resolved here.
- The lane 1 register sequence likely began in the previous chunk, and the lane 2 sequence continues in the next chunk; this slice should be merged with adjacent reports for full per-file lane coverage.
