# Chunk Research: chunk_9cf1d7571b2c_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 64419-66777

## Scope

This chunk is a generated DPCS 4.2.0 shift/mask header slice for `DPCSSYS_CR3` register fields. It contains only C preprocessor macros and register-block comments. There are no functions, structs, enums, inline helpers, includes, conditionals, or executable statements in this range.

The chunk starts in the middle of `DPCSSYS_CR3_SUP_DIG_SUP_OVRD_OUT`, covers the rest of the CR3 supervisor digital/analog PLL and calibration area, covers most of CR3 lane 0 TX/control/status/analog TX fields, starts CR3 lane 1 ASIC TX/RX field groups, and ends in the middle of `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_ASIC_IN_0`. The visible range has 2,147 `#define` lines: 1,083 visible `__SHIFT` constants and 1,072 visible `_MASK` constants across 212 visible register comments. The shift/mask count mismatch is expected because the first and last register blocks are partial.

## APIs And Data Defined

- The exported API is a macro namespace of generated constants named `DPCSSYS_CR3_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR3_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define field bit positions. `_MASK` constants define the already-shifted bit masks for the same fields, mostly as 16-bit-style `0x0000....L` literals.
- This chunk does not define register addresses. Matching `ixDPCSSYS_CR3_*` address macros live in the companion offset header, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`.
- The field names are part of the generated API surface used by AMD display register helpers and token-pasting code.

Visible supervisor block families include:

- Digital override inputs/outputs for supervisor-level RTUNE, reference clock, bandgap, MPLLA/MPLLB state, voltage boost/VREF, prescaler, and override-enable bits.
- MPLLA and MPLLB ASIC input groups for PLL enable, standby, clock divider, VCO frequency, multiplier, fractional-N, spread-spectrum control, SSC peak/step values, divided clock, and HDMI clock dividers.
- Supervisor ASIC inputs and analog level/bandgap/charge-pump inputs for reset, reference clock, burn-in/powerdown test, RTUNE request/ack, PLL state, bandgap state, and calibration codes.
- Analog supervisor registers for prescaler, RTUNE control/status, bandgap controls, MPLLA/MPLLB misc/override/ATB/control/reserved fields, PLL power-control override/status/timer/calibration/DAC output fields, SSC spread type, clock/reset power-up timers, and RTUNE set/stat/count fields.
- Digital-to-analog override outputs and status for MPLLA/MPLLB analog controls, RTUNE outputs, bandgap override outputs, PMIX override outputs, and analog status readback.

Visible lane 0 block families include:

- ASIC lane, TX, and RX override/ASIC input/output groups for loopback, TX/RX reset/invert/data enable/request/low-power detect, pstate, rate, width, MPLLB select, RX detect, beacon, cursor/EQ values, async data, VREG bypass, HDMI mode, FIFO mode, PMA extended FIFO, DCC bypass, and ACK/status fields.
- TX power-control P-state programming for `P0`, `P0S`, `P1`, and `P2`, plus TX power-up timing registers, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, clock alignment, and TX LBERT control.
- RX statistics and matching controls, including load values, data masks, match controls, statistic controls, sample counts, statistic counters, calibration comparator clock control, and statistic stop.
- Digital-to-analog TX override outputs for reset/clock/data/refgen/serialization, termination code, EQ controls, DCC DAC override outputs, status, and extra TX override outputs.
- Lane 0 analog TX direct-control fields for measurement override, power override, alternate bus/ATB, DCC DAC, DCC control, termination code/control, clock override, miscellaneous TX controls, and reserved registers.

Visible lane 1 block families include:

- ASIC lane and TX override/ASIC input/output groups similar to the lane 0 TX groups: loopback controls, TX reset/invert/data enable/request/low-power detect, pstate, rate, width, MPLLB select, RX detect request/result, beacon, cursor values, async controls, VREG bypass, HDMI mode, PMA extended FIFO, DCC bypass, and ACK/status.
- RX override groups for lane 1 begin in this range: RX request/control, CDR/VCO load fields, track/SSC/alignment/clock-shift/disable overrides, low-power detect, inversion, adaptation enables, termination, reset, EQ override fields, and RX output status.
- The final block, `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_ASIC_IN_0`, is only partially visible. Its shifts and the first four masks are in this chunk; the remaining masks continue after line 66777.

## Control Flow

There is no runtime control flow in this chunk. Including translation units receive constants only.

The effective consuming flow is external:

1. A DPCS/DCN source includes `dpcs_4_2_0_offset.h` and `dpcs_4_2_0_sh_mask.h`.
2. Register helper macros combine an `ixDPCSSYS_CR3_*` offset with this chunk's field `__SHIFT` and `_MASK` definitions.
3. Driver code composes, updates, or decodes a register word by shifting field values and applying masks.
4. Hardware behavior occurs only when separate MMIO/indirect-register access code writes or reads the register.

The macros imply hardware sequencing protocols, but do not implement them: PLL enable/standby/calibration, RTUNE request/ack, DCC DAC request/ack, TX/RX P-state transitions, RX adaptation, RX statistics collection, and analog override enable/value programming.

## State And Data Effects

- This header owns no mutable software state and performs no I/O.
- The represented state is CR3 DPCS hardware state: supervisor PLL/reference/bandgap/RTUNE state, lane 0 TX/RX control and status state, and the beginning of lane 1 TX/RX control state.
- Fields named `*_OVRD_EN`, `*_OVRD`, `*_EN`, and paired value fields expose manual override gates. A value field may be inert unless its corresponding enable bit is asserted by consuming code.
- Fields named `REQ`, `ACK`, `START`, `STOP`, `RESET`, `CAL`, `DONE`, `VALID`, and `STAT` participate in command/status or pulse-style hardware protocols that must be sequenced by external code.
- Many fields are packed multi-bit values rather than booleans, including PLL multipliers/dividers, SSC peak/step values, HDMI/div clock settings, RTUNE timing counters, P-state/rate/width fields, TX cursor/EQ fields, DCC DAC controls, statistic masks/matches/counters, and analog calibration/measurement fields.
- Reserved fields are explicitly represented with masks. Consumers should generally preserve them in read-modify-write paths unless hardware documentation says otherwise.

## Dependencies

- The file-level include guard and license are outside the requested range; the guard is `_dpcs_4_2_0_SH_MASK_HEADER`.
- Companion address metadata is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`. For example, the offset header defines `ixDPCSSYS_CR3_SUP_DIG_RTUNE_CONFIG`, `ixDPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P0`, and `ixDPCSSYS_CR3_LANE1_DIG_ASIC_RX_ASIC_IN_0`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both `dpcs/dpcs_4_2_0_offset.h` and `dpcs/dpcs_4_2_0_sh_mask.h`, making it a direct compilation consumer of this generated namespace.
- Exact sample macros from this chunk also appear in adjacent generated families such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dcn_4_1_0_sh_mask.h`. This suggests a generated, versioned register database with repeated CR/lane layouts across ASIC revisions.
- A targeted search outside generated ASIC register headers did not find direct textual users of sampled field macro names from this chunk. They may be consumed through token-pasted generated register tables, included for hardware coverage, or unused in this source snapshot.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit error in a mask or shift can program the wrong PLL, RTUNE, TX/RX, DCC, statistics, or analog override field.
- The range starts and ends mid-register. Parsers or validators must allow missing partner shift/mask definitions at both boundaries.
- Register names differ only by lane number, PLL letter, P-state suffix, or override direction. Copying a lane 0 macro into lane 1 code, or an MPLLA macro into an MPLLB path, can compile while targeting the wrong hardware field.
- Override groups often place a value field next to an enable bit. Setting only the value can have no effect; setting the enable bit with a stale value can force unintended PHY behavior.
- Request/ack and status fields such as RTUNE, DCC DAC, PLL power-control status, TX/RX ACK, and statistics counters require external polling/order guarantees. This header provides no ordering, delays, barriers, or timeout handling.
- `RESERVED_*`, `NC*`, and reserved masks should not be treated as ordinary writable feature fields without hardware documentation.
- Some logical values are split across multiple registers, such as SSC peak/step high/low parts, TX VCM hold and VBOOST timing parts, statistic counters, and analog output/control fragments. Consumers must combine the correct register halves.
- Masks use an `L` suffix and are mostly 16-bit values. Generic bitfield code should still avoid signed-promotion surprises and preserve type expectations in register helper macros.

## Unresolved Cross-Chunk References

- Lines before 64419 contain the comment and earlier shifts for `DPCSSYS_CR3_SUP_DIG_SUP_OVRD_OUT`, including `RTUNE_ACK`, `MPLLA_STATE`, and `MPLLB_STATE` shift definitions. This chunk begins at `BG_LANE_STATE__SHIFT`.
- The preceding supervisor override and prescaler override input blocks are outside this chunk, although their related output and downstream supervisor blocks are visible here.
- Lines after 66777 contain the remaining masks for `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_ASIC_IN_0`, including `LPD`, `PSTATE`, `RATE`, `WIDTH`, adaptation, CDR tracking, and reserved masks.
- Later lane 1 RX ASIC input/EQ/status blocks and the rest of lane 1 power-control/analog RX/TX register definitions continue after this range.
- Register offsets, higher-level register-list structures, and the actual driver sequences for PLL setup, RTUNE, P-state transitions, DCC DAC handshakes, RX adaptation, and statistics collection are outside this chunk.
