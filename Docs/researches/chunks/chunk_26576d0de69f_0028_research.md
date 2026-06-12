# Chunk Research: chunk_26576d0de69f_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 64417-66785

## Scope

This chunk is a generated AMD DPCS 4.2.2 shift/mask header slice for `DPCSSYS_CR3` supervisor and lane register fields. It contains only C preprocessor constants and register-block comments. There are no functions, structs, enums, includes, conditionals, storage definitions, or executable statements.

The range starts in the middle of `DPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0`, with only the final masks for that register visible, then covers a large supervisor digital/analog PLL and tuning span, all visible lane 0 ASIC/TX/status/analog-TX blocks, and the beginning of lane 1 ASIC override blocks. It ends in the middle of `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0`. The visible slice has 2,143 `#define` lines across 227 register blocks: 1,076 visible `__SHIFT` definitions and 1,067 visible `_MASK` definitions. The shift/mask imbalance is from partial register blocks at both boundaries.

## APIs And Data Defined

The public API surface is generated macro metadata in the forms:

- `DPCSSYS_CR3_<BLOCK>__<FIELD>__SHIFT`
- `DPCSSYS_CR3_<BLOCK>__<FIELD>_MASK`

`__SHIFT` constants define bit positions for fields in 16-bit DPCS register words. `_MASK` constants define the corresponding field masks, generally as `0x....L` long integer literals. The chunk does not define register addresses; it must be paired with `dpcs_4_2_2_offset.h` and the AMD display register-access helpers.

Major visible register families are:

- `SUP_DIG_MPLLA` and `SUP_DIG_MPLLB` override, spread-spectrum, fractional-N, charge-pump, ASIC-input, divider-clock, HDMI-clock, MPLL power-control, timer, calibration, DAC, and spread-type fields.
- Supervisor override/status fields including `SUP_OVRD_IN`, `PRESCALER_OVRD_IN`, `SUP_OVRD_OUT`, `LVL_OVRD_IN`, `DEBUG`, `ASIC_IN`, `LVL_ASIC_IN`, `BANDGAP_ASIC_IN`, and analog override output/status blocks.
- `SUP_ANA` prescaler, RTUNE, bandgap, switch power-measurement, MPLLA/MPLLB miscellaneous, override, ATB, control, and reserved fields.
- Clock/reset and RTUNE programming/status fields, including background/reference power-up timing, VPHUD, RTUNE configuration, counters, set values, status values, and TX calibration code.
- `LANE0_DIG_ASIC` lane/TX/RX override and ASIC mirror fields for request/data enable, pstate, rate, width, PLL selection, reset, HDMI mode, detect-RX, invert, low-power detect, DC coupling, extended FIFO, MPHY mode, boost, DCC bypass, ACK, DETRX result, and related status.
- `LANE0_DIG_TX_PWRCTL` fields for TX P0/P0S/P1/P2 power-state programming, power-up timing, DCC bank access, DCC DAC control/range/selection/ack/address, TX clock alignment, and LBERT control.
- `LANE0_DIG_RX_STAT` fields for RX statistic load values, pattern masks/matches, statistic controls, sample count, seven counters, calibration comparator clock control, match controls, and stop controls.
- `LANE0_DIG_ANA` digital-to-analog TX override outputs, TX termination-code override, TX EQ override, analog status, TX DCC DAC override outputs, and a second TX override output block.
- `LANE0_ANA_TX` direct analog TX controls for override measurement, power override, alternate bus/ATB, DCC DAC, DCC control, term-code control, override clocking, miscellaneous TX drive/vreg/inversion fields, and reserved/non-connected fields.
- Initial `LANE1_DIG_ASIC` blocks mirroring the lane 0 ASIC lane/TX override input and TX override output layout, ending partway through RX override input 0.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated declaration order: each register comment is followed by its field shifts and masks.

At compile time, consumers include this header with the matching offset header and use token-pasted register names or explicit macro names to manipulate MMIO values. The implied consuming flow is:

1. Select a register address/index from `dpcs_4_2_2_offset.h`, such as `ixDPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0`, `ixDPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P0`, or `ixDPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0`.
2. Read or prepare a 16-bit register value through AMD display/DC register helpers.
3. Encode a field by shifting by `__SHIFT` and applying `_MASK`, or decode by masking and shifting back.
4. Write the composed value back through the external register accessor.

The macro groups imply hardware protocol sequences, but do not implement them: MPLL override/programming, SSC/fractional-N updates, PLL power-state/timer programming, RTUNE handshakes, DCC DAC request/ack paths, TX power-state transitions, RX statistics sampling, and lane override enable/value pairing.

## State And Data Effects

This header slice has no mutable software state and performs no I/O by itself. It describes hardware register state that external driver code may read or write.

Important state patterns visible in the fields include:

- Override-gate/value pairs, usually named `*_OVRD_EN`, `OVRD_EN`, or `EN`, where a value bit or packed field affects hardware only when the associated override/enable bit is asserted.
- MPLLA/MPLLB control fields for enable, standby, VCO frequency, TX clock divider, calibration force, clock sync override, fractional-N numerator/denominator pieces, SSC peak/step values, charge-pump proportional/integral settings, and power-control status.
- Analog supervisor state for bandgap, RTUNE, MPLL ATB/control, power measurement, reserved bits, and analog override output readbacks.
- Timing/counter state for MPLL lock/stable timers, background/reference power-up timing, RTUNE counters, TX power-up timings, RX statistics sample count, and statistic counters.
- Lane 0 TX state for pstate-specific analog reference generation, clocks, reset, serial enable, data enable, VCM hold, RX detect, VBOOST, and DCC compensation calibration.
- Lane 0 diagnostic/statistical state for RX pattern matching, statistic collection, stop/start-style controls, comparator clocking, and counter readout.
- Analog TX drive/equalization state for term-code, EQ cursor/leg controls, DCC DAC, VREG, slew, inversion, peaking, and power/measurement overrides.

Reserved, `NC*`, and `RESERVED_*` fields are represented as masks just like active fields. Consumers should preserve them during read-modify-write unless the hardware specification explicitly allows overwriting them.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`. It provides the register indices/addresses for the fields in this slice, including `ixDPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0` at line 7652, `ixDPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P0` at line 7800, and `ixDPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0` at line 7876.
- One non-generated include site was visible in this repository snapshot: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes both `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`.
- Correct use depends on AMD display register helper layers that combine register offsets with generated shift/mask constants, often through token-pasted register and field names.
- The semantic contracts for MPLL programming, RTUNE, DCC DAC handshakes, TX power-state transitions, RX statistics, and analog TX tuning are not encoded here. They come from hardware documentation and consuming display/PHY code.
- Neighboring DPCS versions, such as `dpcs_4_2_0` and `dpcs_4_2_3`, define analogous CR3 register indices and likely share much of this layout, but this chunk itself is specific to `dpcs_4_2_2`.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit mask or shift error can corrupt PLL setup, clock selection, RTUNE, TX power sequencing, DCC calibration, RX statistics, or analog TX drive/equalization.
- Field names are API. Generated register helpers and token-pasting code require exact spelling, including lane number, `MPLLA` versus `MPLLB`, `OVRD`, `ASIC_IN`, `PWR_CTL`, and reserved/NC field names.
- The first and last visible register blocks are incomplete. Automated validation must not assume every register in this range has complete shift and mask sets.
- Many fields are packed multi-bit values, not booleans: multipliers, TX clock divisors, fractional-N values, SSC peak/step fields, charge-pump settings, pstate/rate/width fields, timing values, DCC DAC selectors, statistic counters, and analog tuning codes.
- Boolean control bits often sit adjacent to multi-bit value fields. Incorrect masking can accidentally enable an override, assert reset, force calibration, suppress a clock, or change a power-state value.
- MPLLA and MPLLB blocks are highly parallel. Copying an `MPLLA` macro into an `MPLLB` access path, or vice versa, may compile in handwritten code but program the wrong PLL field.
- Lane 0 and lane 1 ASIC override blocks are also parallel. Cross-lane mistakes can target the wrong lane's bitfield or combine a lane 0 mask with a lane 1 offset.
- Handshake-like fields such as RTUNE request/ack, DCC DAC request/ack, TX/RX ASIC ACK/result fields, statistic start/stop/done controls, and calibration/status bits require external sequencing. This header provides no ordering, polling, timeout, or locking guarantees.
- The mask literals use an `L` suffix. Consumers should continue using the existing AMD register types/helpers so sign-extension or type-width assumptions do not leak into field extraction.

## Unresolved Cross-Chunk References

- Lines before 64417 contain the comment and earlier shift/mask definitions for `DPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0`; this chunk only includes its final masks from `MPLLA_CAL_FORCE_MASK` through `RESERVED_15_15_MASK`.
- Lines after 66785 contain the remaining masks for `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0`, including at least `RATE`, `RATE_OVRD_EN`, `WIDTH`, `WIDTH_OVRD_EN`, and `RESERVED_15_13` masks shown immediately after the requested range.
- Later lane 1 RX override, ASIC input, TX/RX power-control, statistics, digital-to-analog, and analog TX/RX blocks are outside this chunk.
- Earlier CR3 register definitions, the file license/include guard, and any CR0-CR2 or pre-CR3 DPCS definitions are outside this range.
- The actual MMIO address values and base-instance mapping are in `dpcs_4_2_2_offset.h` and resource code, not in this shift/mask chunk.
- Any driver logic that sequences MPLL, RTUNE, DCC, TX power, RX statistics, or analog TX programming is outside this generated macro slice.
