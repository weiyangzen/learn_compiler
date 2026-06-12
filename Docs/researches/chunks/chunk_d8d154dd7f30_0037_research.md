# Chunk Research: chunk_d8d154dd7f30_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 85851-88207

## Scope

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header slice. It contains only C preprocessor constants: no functions, types, local variables, conditionals, includes, or executable statements. The exported surface is a set of `#define` macros for register bit positions and masks.

The range starts inside the `DPCSSYS_CR4_LANE0_DIG_ANA_TX_OVRD_OUT_2` register field list and continues through lane 0 analog TX definitions, nearly all visible lane 1 digital/analog TX and RX definitions, and ends at the final mask for `DPCSSYS_CR4_LANE1_ANA_RX_ATB_MEAS1`. The next register, `DPCSSYS_CR4_LANE1_ANA_RX_ATB_MEAS2`, begins after this chunk.

## APIs And Macro Surface

The public API in this chunk is the generated macro namespace used by AMDGPU display/DPCS register access code. Field constants follow the standard generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk contains 1,069 shift macros and 1,075 mask macros, grouped by 213 register comments. The extra masks come from the chunk starting mid-register: the first visible register's comment and first shift macro are in the previous range.

Major register families visible here include:

- Tail of lane 0 digital-to-analog TX override output: `DPCSSYS_CR4_LANE0_DIG_ANA_TX_OVRD_OUT_2`.
- Lane 0 analog TX controls: measurement override, power override, alternate bus, ATB measurement selection, DCC DAC/control, termination code/control, clock override, miscellaneous fields, and reserved registers.
- Lane 1 digital ASIC override/input/output blocks: TX and RX override inputs, ASIC input/output mirrors, EQ and CDR/VCO ASIC fields, OCLA, and additional TX/RX override outputs.
- Lane 1 TX power-control blocks: TX p-state controls for P0/P0S/P1/P2, TX power-up timing, DCC bank access, DCC DAC control/range/select/ack/address, clock alignment, and LBERT control.
- Lane 1 RX power, VCO, CDR, DPLL, adaptation, statistics, and MPHY controls: RX p-state controls, RX power-up timing, VCO calibration control/status, XAUI communication mask, LBERT control/error, CDR control/status, DPLL frequency bounds, adaptation configuration/status, DFE/slicer offsets, stat-match/stat-count controls, and PWM/termination helpers.
- Lane 1 digital-to-analog TX/RX override outputs: analog TX overrides, TX termination and EQ overrides, analog RX control/power/VCO/CAL/DAC/AFE/scope/slicer/phase/signal-change controls, analog status registers, RX termination overrides, MPHY overrides, signal detect overrides, and TX DCC DAC override outputs.
- Lane 1 analog TX controls: same broad categories as lane 0 analog TX, including measurement, power, alternate bus, ATB, DCC, termination, clock, misc, and reserved blocks.
- Lane 1 analog RX controls through `ANA_RX_ATB_MEAS1`: CDR clock startup/enable controls, IQ phase/loopback clock controls, CDR deserializer, slicer controls, AFE/DFE/deserializer/loopback power controls, signal quality controls, calibration mux controls, register-reference overrides, and first ATB measurement selector.

There are no callable APIs. Consumers use these symbols as compile-time constants for packing, masking, updating, or decoding DPCS MMIO register fields.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is source-order grouping by register comment:

1. Finish the lane 0 `DIG_ANA_TX_OVRD_OUT_2` register started earlier.
2. Define the lane 0 analog TX register fields.
3. Define lane 1 digital ASIC override and ASIC mirror fields.
4. Define lane 1 TX and RX digital control/status fields.
5. Define lane 1 digital-to-analog override output fields.
6. Define lane 1 analog TX fields.
7. Define the beginning of lane 1 analog RX fields through `ANA_RX_ATB_MEAS1`.

Runtime ordering, polling, read/modify/write behavior, and side effects are handled by external register access code. This chunk only supplies bit offsets and masks.

## State Model

The macros describe hardware register state, not software-owned state. The state represented in this range includes:

- Override state: many `ovrd_*`, `*_OVRD_EN`, and `*_reg` fields select whether hardware-controlled signals are overridden by software-visible register values.
- Lane power state: TX/RX p-state controls, enable bits, reset/done bits, power-up timing fields, and fast-start/loopback/refgen/clock/data/serial enable fields.
- Analog TX state: ATB measurement routes, DCC DAC code and selection, termination code/update/reset controls, clock enables, VCM hold, pull-up/down, VREF, and miscellaneous low-voltage or ring-control fields.
- Analog RX state: CDR/VCO startup and calibration, deserializer and word-clock enable, slicer controls, AFE/DFE/CTLE/VGA/ATT fields, signal quality threshold/response, register-reference overrides, and ATB measurement selectors.
- Link test/debug state: LBERT enable/error fields, OCLA control, JTAG/ACJTAG fields, alternate bus controls, scope controls, statistics match/count controls, and clear/status fields.
- Adaptation and equalization state: RX adaptation configuration, ATT/VGA/CTLE/DFE tap statuses, DAC control selection, DFE data/error offset registers, and slicer level controls.

Most masks are 16-bit-limited register fields such as `0x0000FFFFL`, `0x000000FFL`, or narrower bitfield masks, though many control groups use only low bits and reserve the upper byte as `RESERVED_15_8`. The `L` suffix means consumers should use register-width-safe integer handling when composing values.

## Dependencies And Integration

This chunk has no local include dependencies or type dependencies. It depends on the C preprocessor and on the generated hardware register specification that produced the macro names and numeric values.

Integration dependencies are external to the slice:

- Companion DPCS 4.2.0 register offset/address headers provide the MMIO register addresses; this `*_sh_mask.h` file provides only field shifts and masks.
- AMDGPU display/DPCS register access helpers are responsible for applying masks and shifts consistently, usually through generated register tables or `REG_SET`/`REG_UPDATE`-style access patterns.
- The lane 0 and lane 1 naming patterns imply generated per-lane register replication. Consumers must pair lane-specific shift/mask macros with the matching lane-specific register offset macros.
- Hardware access semantics such as read-only, write-one-to-clear, reset value, latch timing, and volatile status behavior are not encoded in this chunk.

## Risks

- Boundary incompleteness: line 85851 starts after the `TX_ANA_FAST_START__SHIFT` definition and after the register comment for `DPCSSYS_CR4_LANE0_DIG_ANA_TX_OVRD_OUT_2`, so that register cannot be validated fully from this chunk alone.
- Boundary incompleteness at the end: this chunk ends cleanly at `DPCSSYS_CR4_LANE1_ANA_RX_ATB_MEAS1`, but the broader analog RX ATB measurement sequence continues in the next chunk with `ANA_RX_ATB_MEAS2` and later registers.
- Generated repetition across lanes and p-states is fragile. A wrong copied mask or shift can affect only one lane, one p-state, or one TX/RX path while neighboring fields remain valid.
- Override fields can force analog or digital hardware behavior. Incorrect consumers can disable clocks, power paths, calibration, loopback, DFE/AFE, or termination behavior by composing an otherwise syntactically valid register value.
- Status, clear, ack, and error fields appear near control fields. The header does not encode whether these are read-only, write-one-to-clear, self-clearing, latched, or timing-sensitive, so naive read/modify/write use may have hardware side effects.
- Reserved and `NC*` fields have masks like normal fields. Consumers should avoid programming them unless the hardware specification explicitly requires it.
- Masks use `L`-suffixed integer literals. Code that treats them as signed `long` instead of unsigned register masks can be risky on unusual build assumptions, especially when combining with wider generated constants elsewhere in the file.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `DPCSSYS_CR4_LANE0_DIG_ANA_TX_OVRD_OUT_2` is outside this range, including the register comment and `TX_ANA_FAST_START__SHIFT`.
- Previous chunk: earlier lane 0 digital-to-analog override output registers, including the TX DCC DAC override output sequence, provide context for the lane 0 tail at this chunk's start.
- Next chunk: `DPCSSYS_CR4_LANE1_ANA_RX_ATB_MEAS2`, `ANA_RX_ATB_MEAS3`, and later lane 1 analog RX/register families continue after line 88207.
- Whole-file context: include guards, file provenance, companion offset macros, and any address-block comments are outside this exact line range.
- External hardware context: access permissions, reset defaults, field enumerations, side-effect semantics, and timing requirements must be resolved from the generated register source or higher-level AMDGPU display code.
