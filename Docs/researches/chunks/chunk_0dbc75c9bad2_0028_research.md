# Chunk Research: chunk_0dbc75c9bad2_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 67012-69402

## Scope

This chunk is a generated DCN 4.1.0 shift/mask header slice for DPCSSYS CR0 lane register fields. It contains only C preprocessor macros and register-block comments. There are no functions, structs, enums, inline helpers, includes, conditionals, or executable statements.

The range starts in the middle of `DPCSSYS_CR0_LANE0_DIG_ANA_TX_OVRD_OUT_2`, then finishes lane 0 analog TX field masks, covers a large lane 1 digital/ASIC/PHY control span, and ends in the middle of `DPCSSYS_CR0_LANE1_ANA_RX_CAL2`. The visible chunk has 2,182 `#define` lines across 209 register comments; 1,089 visible field macros are `__SHIFT` definitions and 1,093 are `_MASK` definitions. The shift/mask count mismatch is expected from partial register blocks at both boundaries.

## APIs And Data Defined

- The public API surface is generated `#define` constants named `DPCSSYS_CR0_LANE[0|1]_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR0_LANE[0|1]_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` values define the bit position of each hardware field. `_MASK` values define the field bitmask inside a 16-bit register word, almost always with `L` suffix literals such as `0x0001L`, `0x00FFL`, or `0xFFFFL`.
- The chunk is field metadata only; companion offset/address macros and any accessors live elsewhere.
- Sixteen visible register comments belong to lane 0. These complete the lane 0 analog TX region for measurement override, TX power override, alternate bus/ATB measurement, DCC DAC control, TX termination code, TX clocks, miscellaneous drive controls, TX mux/vreg controls, and reserved/non-connected fields.
- The remaining 193 visible register comments belong to lane 1. Major groups are lane/ASIC override inputs and actual ASIC inputs, TX/RX power-control and timing, TX DCC DAC programming, TX clock alignment and LBERT, RX VCO calibration, RX CDR/DPLL controls, RX adaptation/status/statistics blocks, MPHY low-speed PWM/termination controls, digital-to-analog TX/RX override outputs, analog status readbacks, and final lane 1 analog TX/RX direct-control fields.

Important visible field families include:

- Lane 1 ASIC override controls for TX/RX request, data enable, pstate, rate, width, reset, invert, low-power detect, PLL selection, HDMI mode, PMA extended FIFO, MPHY mode, boost, DC coupling, DCC bypass, CDR tracking, SSC, alignment, termination, IQ phase adjustment, and EQ settings.
- Lane 1 ASIC actual signal mirrors for TX/RX control, EQ, CDR/VCO load values, ACK/VALID/adaptation status, and loopback signals.
- TX power-state programming for P0, P0S, P1, and P2, including analog refgen, VCM hold, clocks, reset, serial enable, digital clock, data enable, RX-detect allow, VBOOST allow, and DCC compensation calibration.
- RX power-state programming for P0, P0S, P1, and P2, including AFE, clock regulator, clock enable, deserializer, CDR, VCO reset/calibration/continuous calibration, and digital clock enable.
- RX VCO calibration controls and status for fixed counts, calibration reset/continuous calibration, tune start/steps, skip bits, timing windows, final counters, and up/too-fast/correct status.
- RX adaptation controls for CTLE, VGA, attenuation, DFE taps, thresholds, mu values, reset bits, status readback codes, DFE DAC offsets, slicer controls, and DAC control selectors.
- RX statistics controls for pattern masks/matches, sample count, seven stat counters, clock/comparator timing, stop, valid-loss handling, and delayed data/scope selection.
- Digital-to-analog override outputs for TX data/refgen/clock/reset/serial/rate/RX-detect, TX term code and EQ leg controls, RX data-rate/DFE/adaptation/loopback clock, RX power, VCO frequency tune, RX calibration DACs, AFE attenuation/VGA/CTLE, scope, slicers, IQ phase, terminal code, MPHY SQ/PWM, signal detect, and TX DCC DAC controls.
- Analog direct-control registers for lane 1 TX measurement/power/clock/DCC/termination/vreg/reserved fields and RX clock/CDR/deserializer/slicer/power/SQ/calibration fields.

## Control Flow

There is no runtime control flow in this chunk. All behavior is indirect through code that includes this header and uses token-pasted register/field names with MMIO helpers.

The typical consuming flow is:

1. A DCN 4.1.0 display or PHY source includes this generated `*_sh_mask.h` header together with the matching offset header.
2. Register accessor macros paste a register and field name into `DPCSSYS_CR0_LANE1_...__FIELD__SHIFT` and `..._MASK`.
3. The consumer shifts a field value by the `__SHIFT`, masks it with `_MASK`, then writes or updates the underlying MMIO register.
4. Readback paths apply the same mask and shift to extract field state from hardware.

The macro groups imply several hardware state-machine sequences even though they are not implemented here: TX/RX pstate transitions, DCC DAC request/ack handshakes, VCO calibration reset/run/status polling, CDR/DPLL programming, RX adaptation start/reset/status collection, stat-counter start/stop/sample completion, and digital override enable/data pairs.

## State And Data Effects

- This header slice has no mutable software state and performs no hardware I/O by itself.
- Consumers use these constants to modify hardware state in DPCSSYS CR0 lanes, mainly lane 1 in this chunk.
- Fields ending in `_OVRD_EN`, `OVRD_...`, or `..._OVRD_EN` are override gates. Their paired value fields only affect hardware when the corresponding enable bit is asserted by a consumer.
- Fields named `REQ`, `ACK`, `START`, `STOP`, `RESET`, `*_CLK`, `*_SELF_CLEAR_DISABLE`, and `*_DONE` form implied command/status or pulse-style protocols. Incorrect masking can leave a request unacknowledged, suppress self-clearing pulses, or poll the wrong status bit.
- Timing and counter fields such as `TX_VCM_HOLD_TIME_*`, `TX_RXDET_TIME`, `RX_AFE_EN_TIME`, `RX_FAST_START_TIME`, `RX_VCO_STARTUP_TIME`, `SMPL_CNT1`, and `STAT_CNT_*` encode multi-bit values rather than booleans.
- Some logical values are split across registers, for example `TX_VCM_HOLD_TIME_14_0` plus `TX_VCM_HOLD_TIME_17_15`, `TX_VBOOST_DIS_TIME_12_0` plus `TX_VBOOST_DIS_TIME_13`, `RX_REF_LD_VAL_5_0` plus `RX_REF_LD_VAL_6`, TX EQ leg pull enable/direction fields, and RX statistics pattern/mask high/low halves.

## Dependencies

- The matching offset header is expected to define the MMIO register addresses for these field macros. This chunk only defines bit layout.
- Consumers depend on AMD display register helpers that combine offsets with masks/shifts, commonly via generated register-list structures and macros in the DRM AMD display/DCN code.
- This file is generated register metadata; its authoritative source is likely an ASIC register database outside the repository source slice.
- Lane 0 and lane 1 field layouts are strongly related. The lane 1 analog TX fields in lines 69048-69273 mirror the lane 0 analog TX fields in lines 67018-67243, which helps consumers or generators reuse per-lane logic by substituting the lane number.
- DCC, VCO, adaptation, statistics, and MPHY groups depend on hardware protocols not defined in this header. Correct use requires neighboring driver code and hardware sequencing documentation.

## Risks And Invariants

- Exact numeric mask/shift fidelity is the primary invariant. A one-bit error can corrupt PHY power sequencing, link training, equalization, VCO calibration, DCC compensation, signal detect, or debug/statistics collection.
- Field names are part of the API. Token-pasting consumers require exact register and field spelling, including lane number, block name, suffix ordering, and spellings such as `TRESH`, `PTTRN`, `OVRD`, `ADPT`, and `PHUG`/`FRUG`.
- Shift/mask pairs must remain consistent: for each complete field, the mask should match the bit width implied by the shift and neighboring fields. Local mismatch checks must account for the chunk starting and ending mid-register.
- Reserved, `NC*`, and `RSVD*` fields are still defined masks. Driver code should generally preserve them on read-modify-write unless the hardware contract says otherwise.
- Many fields are boolean single-bit gates next to multi-bit value fields. Treating a multi-bit field such as pstate, rate, width, EQ taps, VCO tune, DPLL frequency, DAC control, or statistic counter as a boolean would silently produce wrong programming.
- Handshake fields such as DCC DAC `REQ`/`ACK`, RX statistic `SC1_START`/`SC1_STOP`/`SMPL_CNT1_DONE`, and VCO calibration done/status fields must be sequenced by consumers. This header does not enforce ordering or waits.
- Cross-lane copy mistakes are plausible because lane 0 and lane 1 analog TX blocks have nearly identical field names and masks. A lane 0 macro used for lane 1 would compile only if referenced explicitly, but would target the wrong register field set when paired with offsets.
- The header is not self-contained at this range. A parser that expects complete register comments with both shift and mask sets will flag false positives at the first and last visible blocks.

## Unresolved Cross-Chunk References

- Lines before 67012 contain the comment and `__SHIFT` definitions for `DPCSSYS_CR0_LANE0_DIG_ANA_TX_OVRD_OUT_2`; this chunk only sees its mask tail.
- Lines after 69402 contain the remaining masks for `DPCSSYS_CR0_LANE1_ANA_RX_CAL2`, including at least the override and reserved mask definitions implied by the visible shifts.
- The offset/address macros for these registers are outside this chunk, so absolute MMIO addresses and base-index placement cannot be resolved here.
- Driver code that consumes these fields is outside this chunk; the actual sequences for power states, calibration, DCC DAC handshakes, adaptation, statistics, and override programming remain external.
- Later lane 1 analog RX registers after `ANA_RX_CAL2` are outside the range, so the analog RX direct-control block is only partially covered.
