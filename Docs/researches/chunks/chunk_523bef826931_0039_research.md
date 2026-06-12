# Chunk Research: chunk_523bef826931_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 90577-92957

## Scope

This chunk is part of an AMD GPU DPCS ASIC register shift/mask header. It contains only preprocessor constants: each hardware register block is introduced by a `//DPCSSYS_...` comment and followed by paired `__SHIFT` and `_MASK` macros for individual bitfields. There are no C functions, structs, enums, runtime branches, or storage definitions in this range.

The visible register coverage spans:

- Tail of `DPCSSYS_CR4_LANE2_ANA_RX_ATB_REGREF`, then lane 2 analog RX ATB measurement and reserved registers.
- A large lane 3 register group covering DIG/ASIC TX/RX override and status paths, TX power-control/pstate timing, RX statistic/match counters, digital-to-analog TX override fields, and lane 3 analog TX fields.
- `RAWCMN` common digital controls for PHY reset, MPLLA/MPLLB override, SSC, MPLL state, SRAM init, supervisor/always-on common power and resistance handshake, VREF stats, reference range, and common RTUNE values.
- `RAWLANE0` PCS/PMA/FSM/IRQ/TX/RX control fields, beginning around line 92019 and continuing through an incomplete `DPCSSYS_CR4_RAWLANE0_DIG_RX_CTL_UPCS_OCLA` block at the chunk end.

## APIs And Data Surface

The exported API surface is the macro namespace itself. Consumers include this header and combine the constants with register read/modify/write helpers elsewhere in the AMD DRM tree. The naming contract is consistent:

- `DPCSSYS_CR4_<unit>_<register>__<field>__SHIFT` gives the starting bit index.
- `DPCSSYS_CR4_<unit>_<register>__<field>_MASK` gives the bit mask after shifting.
- Most registers in this range use only the lower 16 bits and reserve the rest through `RESERVED_15_*` masks.
- Multi-bit fields are represented by contiguous masks, for example lane rate, width, pstate, cursor values, MPLL divider controls, SSC controls, RTUNE values, IRQ masks, and counters.

Notable macro families visible in this chunk:

- Lane 2 analog RX ATB: `DPCSSYS_CR4_LANE2_ANA_RX_ATB_MEAS1` through `MEAS4`, `FRC`, and `RESERVED1`; these expose ATB measurement enables, RX/CDR/VCO measurement muxes, forced calibration VREF, and reserved/NC fields.
- Lane 3 ASIC-facing override/input/output: `LANE_OVRD_IN`, `TX_OVRD_IN_0` through `_5`, `TX_OVRD_OUT`, `TX_OVRD_OUT_1`, `RX_OVRD_OUT_0`, `LANE_ASIC_IN`, `TX_ASIC_IN_*`, `TX_ASIC_OUT`, and `RX_ASIC_OUT_0`. These macros describe request/ack, reset, pstate, rate, width, data enable, loopback, detect-RX, polarity invert, LPD, MPLLB selection, async/beacon controls, TX equalization cursors, HDMI/MPHY mode, and repeater/master-lane coordination fields.
- Lane 3 TX power and calibration: `TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, power-up timing registers, DCC bank/DAC controls, TX clock alignment, and LBERT controls. These fields model analog reference generation, driver/termination power state, DCC/reset behavior, and timing windows.
- Lane 3 RX statistic collection: `RX_STAT_*` blocks provide data masks, match controls, statistic control, sample count, statistic counters, calibration compare clock control, match control extensions, and a statistic stop bit.
- Lane 3 digital-to-analog TX controls and analog TX: `DIG_ANA_TX_OVRD_OUT`, term-code overrides, EQ override outputs, analog status, DCC DAC overrides, `ANA_TX_OVRD_MEAS`, power overrides, alternate bus, ATB, DCC, term-code control, override clock, and misc/reserved TX fields.
- RAW common digital controls: `RAWCMN_DIG_*` blocks expose reset, MPLLA/MPLLB clock/divider/bandwidth/SSC/FRACN override controls, MPLL state/off/force timing, SRAM init status, OCLA, supervisor analog override, firmware/PCS ID fields, RTUNE values for RX/TXDN/TXUP indexes 0-7, SRAM bitline config, common power-gating override, supervisor override, VREF status, resistance handshake, reference range override, and MPLL powerdown timing.
- RAW lane 0 PCS/PMA/FSM/IRQ/TX/RX controls: PCS transfer override/input/output blocks for TX/RX, RX adaptation fields, EQ/termination/phase calibration fields, FSM fast-path calibration/adaptation controls and status, IRQ status/clear/mask fields, PMA transfer fields, MPHY overrides, TX control, and partial RX control blocks.

## Control Flow

There is no executable control flow in this chunk. The implied hardware control flow is encoded as register-level protocol fields:

- Override pairs typically use a value bit or multi-bit value plus an enable bit, such as `*_OVRD_VAL` with `*_OVRD_EN`, or signal-specific variants like `REQ`/`REQ_OVRD_EN`, `RESET`/`RESET_OVRD_EN`, `PSTATE`/`PSTATE_OVRD_EN`, and `RATE`/`RATE_OVRD_EN`.
- Handshake paths are represented by request/acknowledge fields. Examples include TX/RX `REQ` and `ACK`, DCC DAC request/ack/address/data, RTUNE request/ack, reset request/ack fields, and IRQ clear fields.
- Power and clock sequencing are represented through pstate bitfields, MPLL state bits, power-up/power-down counters, clock enable/select fields, and `*_ALLOW_RXDET` gating bits.
- Measurement, calibration, and debug flows are represented by ATB measurement selects, VREF calibration done/status bits, RX statistics collection controls, OCLA data/clock enable bits, FSM fast calibration controls, and TX/RX continuous calibration status bits.
- Interrupt flow is modeled as separate status, clear, and mask registers. IRQ status bits for RX reset/request/rate/pstate/adapt, lane mode, phase-2 calibration, loopback, DCC on-demand, TX reset, and TX request each have corresponding clear or mask macros where visible.

## State Represented

The macros describe hardware state rather than software state. Visible state categories include:

- Lane operating state: pstate, rate, width, MPLL selection, lane number, TX/RX request and acknowledge, reset, data enable, clock ready, loopback enable, lane master/repeater behavior, and cross-lane shift/ack controls.
- Analog and PHY state: TX/RX termination, TX main/pre/post cursors, DCC DAC fields, VREG bypass/override fields, CDR/VCO/ATB measurement selections, VREF calibration, RTUNE RX/TX up/down values, and common analog power/isolation status.
- Power/clock state: MPLLA/MPLLB enable/state, divider/SSC/bandwidth/FRACN controls, PHY function reset, SRAM initialization, SRAM bitline test/configuration, PMA/PCS power stable/enables, TX clock selection/enables, PWM clock selection, and MPLL on/off timing.
- Calibration/FSM state: fast RX startup/adapt/AFE/DFE/bypass/reflvl/IQ/continuous calibration controls, common calibration MPLL/RCAL status, TX DCC status/flags, and RX IQ phase offset.
- Debug/statistics state: RX statistic match masks and counters, ATB/FRC measurement fields, OCLA controls, PCS/firmware ID code fields, and reserved/NC bit coverage.

## Dependencies

This header chunk depends on adjacent generated register-definition material for full usability:

- Address/register offset macros for these field names are not present in this chunk. Code using these masks must pair them with register address definitions from sibling AMD ASIC register headers.
- Earlier chunks likely contain the start of `DPCSSYS_CR4_LANE2_ANA_RX_ATB_REGREF`; this chunk begins with only mask macros for that register and lacks its comment and shift macros.
- Later chunks must complete `DPCSSYS_CR4_RAWLANE0_DIG_RX_CTL_UPCS_OCLA`; this chunk ends after the `DATA_EN`, `CLK_EN`, and `RESERVED_15_4` shift macros and before the matching masks.
- Consumer code is expected to rely on common AMD register helper macros or inline routines that use `_MASK` and `__SHIFT` pairs to pack and extract fields; those helpers are outside this chunk.
- Hardware meaning, legal values, and sequencing constraints for fields like pstate/rate/width, MPLL state, SSC range, RTUNE values, and calibration controls are not defined here; they must come from the ASIC programming guide or driver code that writes these registers.

## Risks And Edge Cases

- Because this is generated bitfield data, a single incorrect shift or mask silently corrupts hardware programming. The highest-risk fields are multi-bit fields such as pstate/rate/width, TX cursor values, DCC DAC controls, SSC/FRACN controls, RTUNE arrays, statistic counters, and IRQ masks.
- Many override registers pair a control value with an enable bit. Driver code must not write only the value bit and forget the corresponding enable, or enable an override while leaving stale value bits in place.
- Reserved and `NC` fields are explicitly masked. Read/modify/write callers should preserve or zero reserved bits according to the hardware contract; this header alone does not state which policy is required.
- The lane numbering mix is easy to misuse. This range transitions from lane 2 analog RX tail to lane 3 lane-specific definitions, then to raw common and raw lane 0 definitions. Mechanical search/replace or copy/paste across lane families can select the wrong namespace while still compiling.
- Register names include similar `IN`, `OUT`, `OVRD_IN`, `OVRD_OUT`, `ASIC_IN`, `ASIC_OUT`, `PCS_IN`, `PCS_OUT`, and `PMA_IN` suffixes. These are direction-sensitive hardware interfaces; using the wrong family could invert intended control/status direction.
- IRQ clear registers expose one-bit clear fields separate from status and mask fields. Treating clear fields as persistent state would be wrong; write-one-to-clear behavior is likely but not specified in this header.
- The chunk boundary cuts through logical register groups at both ends, so validation of pair completeness requires adjacent chunks.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR4_LANE2_ANA_RX_ATB_REGREF` starts before line 90577. Its shift macros, register marker, and full field list must be read from the previous chunk to verify the visible masks.
- `DPCSSYS_CR4_RAWLANE0_DIG_RX_CTL_UPCS_OCLA` continues after line 92957. The mask macros and any following RX control blocks must be read from the next chunk.
- Lane 3 appears to be one instance of a repeated lane template. Neighboring chunks likely contain lane 0-2 or later lane/common variants; cross-lane comparison is needed to detect generator drift or lane-specific exceptions.
- The address-level header for `dpcs_4_2_2` and any generated default/reset-value header are outside this chunk. They are needed to map these field macros to actual MMIO register offsets and reset behavior.
- Runtime users in the DRM driver are outside this oversized header. This chunk cannot establish which fields are actively programmed, which are debug-only, and which are unused generated definitions.
