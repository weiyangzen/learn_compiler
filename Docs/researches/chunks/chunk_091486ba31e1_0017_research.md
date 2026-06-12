# Chunk Research: chunk_091486ba31e1_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 39012-41454

## Scope

This chunk is a generated AMD DPCS 3.1.4 register bitfield header section. It defines C preprocessor constants for hardware register field shifts and masks, using the pattern:

- `DPCSSYS_CR2_*__FIELD__SHIFT`
- `DPCSSYS_CR2_*__FIELD_MASK`

There are no functions, types, executable statements, or in-file control branches. The API exposed by this chunk is the collection of named bitfield constants consumed by AMDGPU display/PHY code when packing, unpacking, or read-modify-writing 16-bit DPCS/PHY control registers.

## API Surface

The chunk begins mid-register-group with lane 2 analog TX EQ override continuation:

- `DPCSSYS_CR2_LANE2_DIG_ANA_TX_EQ_OVRD_OUT_4` and `_5` define the upper/lower pieces of `TX_ANA_CTRL_LEG_PULL_DIR`.
- The preceding `_OUT_0` through `_OUT_3` definitions are outside this chunk, so callers need adjacent chunk context for the complete lane 2 TX EQ override API.

Lane 2 RX/analog definitions then cover:

- RX control and power override outputs: data rate, word/div4 clocks, DFE taps, adaptation enable, loopback clock, AFE/CDR/deserializer power, fast start, and override enables.
- RX CDR/VCO override controls: VCO enable/startup, CDR frequency tune, VCO counter controls, low-frequency mode, frequency-tune clock, and self-clear-disable bits.
- RX calibration and DAC controls: calibration muxes, LPF bypass, slicer calibration, calibration mode/compare enable, DAC value/selection, and DAC override/update strobes.
- RX AFE/slicer/scope controls: attenuator level, AFE gain, CTLE boost, scope phase/clocking, slicer controls, IQ phase adjustment, IQ sense, AFE update enable, and phase-adjust clocking.
- Status and sideband outputs: lane 2 `DIG_ANA_STATUS_0/1`, RX termination-code override, MPHY override, signal detect override, TX DCC DAC override, and TX fast-start/loopback/ACJTAG bits.
- Analog-only lane 2 TX/RX placeholder or reserved-register masks such as `LANE2_ANA_TX_*` and `LANE2_ANA_RX_*`, mostly exposing `RESERVED_15_8`, `NC7_0`, or similar reserved fields.

Lane 3 definitions start at `DPCSSYS_CR2_LANE3_DIG_ASIC_LANE_OVRD_IN` and include:

- ASIC lane/TX/RX override inputs and outputs, including lane loopback, TX request/reset/disable/data enable, P-state, rate, width, MPLL selection, RX detect request/result, beacon/async signals, VREG bypass, main/pre/post cursor values, and cross-lane/master-lane clock/shift controls.
- Direct ASIC-visible lane input/output fields mirroring the override fields, such as `TX_ASIC_IN_*`, `TX_ASIC_OUT`, `RX_ASIC_OUT_0`, and `LANE_ASIC_IN`.
- TX power-control state registers for P0, P0s, P1, and P2. These expose state-specific analog refgen, VCM hold, clock, reset, serializer, digital clock, data enable, RX detect allowance, VBOOST allowance for P2, and DCC comp calibration enable bits.
- TX power-up timing registers for refgen/clock enable timing, VCM hold timing split across low/high registers, VBOOST disable timing, RX-detect time, reset time, serializer enable time, and skip/fast flags.
- TX DCC bank/DAC access fields: bank address/data, DAC control/range/selection/ack/address.
- TX clock alignment and LBERT fields: FIFO bypass, 16b/20b UI shift counts, LBERT mode, pattern, and error trigger.
- RX statistic/match/count blocks: load value/start, data mask, match controls, statistic control fields, stop controls, sample count, and multiple statistic count registers.
- Lane 3 digital-analog TX override/status blocks: TX analog override bits, termination-code overrides, EQ override fields, status, DCC DAC override, fast start, loopback, ACJTAG, and reserved analog TX register masks.

Common raw DPCS definitions start at `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL`:

- Common PHY reset, MPLLA/MPLLB override controls for word-div2, TX clock dividers, div8/div10 clocks, bandwidth override, SSC range/clock/enables, and fractional-N control.
- Common override/status controls: lane FSM operation extension, common override controls for PLL init-cal disable, RTUNE request, HDMI mode, PWM clock select/enable, MPLL state/off/force-on timing, and bank selection.
- Identification/status/debug placeholders: TX calibration code, SRAM init done, OCLA controls, PCS raw ID marker with no fields in this chunk, and firmware ID code words.
- AON common RTUNE values for RX, TXDN, and TXUP lanes 0-7, with repeated 6-bit RX and 10-bit TX tuning fields plus reserved masks.
- AON common SRAM bootloader/power gating/supply/resistance/reference controls, including SRAM bootloader start/bypass/ROM bits, PMA/PCS power-stable overrides, reset isolate/shutdown/power-good override outputs, SUP override input signals, VREF stats, RES override/asics fields, reference range, and misc configuration.

Raw lane 0 definitions start at `DPCSSYS_CR2_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`:

- PCS transfer TX/RX override and PCS-visible fields for request, rate, width, P-state, low-power disable, reset, data enable, clock ready, voltage boost, DCC calibration, TX/RX equalization, adaptation, CDR low-frequency mode, and loopback-related signals.
- RX adaptation/equalization helper fields: adaptation ACK/FOM, TX pre/main/post direction outputs, lane number, reserved registers, ATE override, RX EQ delta IQ override, RX/TX termination controls, RX EQ gain/attenuation/DFE/CTLE override, and PH2 calibration request/ack bits.
- Raw lane 0 FSM controls and monitors: FSM jump address/enable, command start, override enable, break, memory address monitor, status monitor, many fast-path RX/TX calibration/adaptation flags, common MPLL/RCAL status, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, and RX IQ phase offset.
- Raw lane 0 IRQ controls: reset return request, RX reset/request/rate/P-state/adapt request/adapt disable IRQs and clear bits, IRQ masks, lane transceiver mode IRQ, PH2 calibration IRQs, lane RX2TX serial loopback IRQ, DCC on-demand IRQ, and TX reset/request IRQs and clear bits.
- Raw lane 0 PMA transfer fields: lane MPLLA/MPLLB override, supervisor state override, TX/RX request/reset/data enable override paths, loopback overrides, PMA ACK inputs, lane RTUNE request/ack, MPHY/PWM override controls, and RX adaptation IQ phase adjust mapping.

The chunk ends in the middle of `DPCSSYS_CR2_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`: shift definitions and masks for `TX_WAIT_MPLL_OFF_TIME` and P0/P0s/P1/P2 RX-detect allowance are visible, but the next register `TX_CLK_CTL` starts after the line range.

## Control Flow

No runtime control flow exists in this chunk. The effective control flow is deferred to downstream users that combine `*_SHIFT` and `*_MASK` constants into register accesses. Several fields imply hardware sequencing contracts:

- Override pairs follow value/enable or signal/override-enable conventions, for example `*_OVRD_VAL` plus `*_OVRD_EN`, or signal plus `*_OVRD_EN`.
- Self-clearing pulse-style fields are visible in RX VCO, DAC update, AFE update, scope, and phase-adjust controls via `*_SELF_CLEAR_DISABLE` bits.
- Handshake/status pairs are represented by request/ack/result/status fields, such as RX/TX request and ACK, RX detect request/result, RTUNE request/ack, DCC DAC request/ack, PH2 calibration request/ack, and FSM command-ready/status monitors.
- IRQ registers pair event bits with corresponding clear bits and aggregate masks.

## State And Data Model

The state modeled here is hardware register state, not C program state. Important state groups include:

- Per-lane analog state for lane 2 and lane 3 TX/RX PHY controls, equalization, calibration, signal detect, termination, loopback, and status.
- Lane 3 ASIC-facing state, including override values and actual ASIC/PMA-visible input/output bits.
- Common PHY state for PLLs, SSC, fractional-N, RTUNE, power gating, bootloader/SRAM, SUP, PWM, HDMI mode, VREF, and resistance calibration.
- Raw lane 0 PCS/FSM/IRQ/PMA transfer state, including low-level request/ack handshakes and fast calibration/adaptation bypass flags.

Most masks are 16-bit constants ending in `L`. Field widths vary from single-bit flags to split multi-register fields, such as `TX_ANA_CTRL_LEG_PULL_DIR_19_4` plus `_3_0`, `TX_VCM_HOLD_TIME_14_0` plus `_17_15`, and repeated RTUNE value fields.

## Dependencies

This header chunk depends on the surrounding generated register ecosystem:

- Address definitions for these register names are expected in companion headers, likely the matching `*_offset.h` or base-address generated files.
- Callers generally use AMDGPU/DC register helpers/macros to apply these masks and shifts during MMIO access.
- Correct use depends on hardware documentation for DPCS 3.1.4 semantics, reset values, write-one-to-clear behavior, pulse/self-clearing behavior, reserved-bit handling, and ordering between requests and acknowledgements.
- The chunk is line- and namespace-contiguous with adjacent chunks for the same header. Several logical register groups begin before or continue after this range.

## Risks

- Reserved fields are explicitly masked throughout. Callers must preserve reserved bits during writes unless generated accessors or hardware guidance state otherwise.
- Many override registers have separate value and enable bits. Setting an override value without its enable bit, or leaving an enable bit asserted after a diagnostic sequence, can produce confusing PHY state.
- Self-clearing controls expose `*_SELF_CLEAR_DISABLE` bits. Misusing these can turn pulse-style update controls into latched behavior or prevent expected hardware auto-clear sequencing.
- Handshake fields require polling/ordering not represented by this header. Examples include DCC DAC `REQ/ACK`, RTUNE `REQ/ACK`, TX/RX request/ack, PH2 calibration request/ack, and FSM command-ready/status.
- Split fields require coordinated writes across adjacent registers. Partial updates can corrupt EQ direction, VCM timing, VBOOST timing, or other multi-register values.
- IRQ status/clear/mask definitions are present but semantics such as write-one-to-clear are not encoded in the macro names.
- The chunk mixes lane 2 tail definitions, full/partial lane 3 definitions, common raw definitions, and raw lane 0 definitions. Consumers or documentation generators should not infer a single lane domain from the line range.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR2_LANE2_DIG_ANA_TX_EQ_OVRD_OUT_0` through `_OUT_3` are immediately before line 39012 and are needed to understand the full lane 2 TX EQ override group.
- Lane 2 analog RX comments with no visible fields, such as `LANE2_ANA_RX_CLK_1`, `CLK_2`, `CDR_DES`, `SLC_CTRL`, `PWR_CTRL2`, and `CAL1`, likely have no fields or have definitions outside this chunk; adjacent chunks should confirm.
- The complete header prologue, include guards, generated-file comments, and any address-register pairing are outside this chunk.
- `DPCSSYS_CR2_RAWCMN_DIG_PCS_RAW_ID_CODE` appears as a comment-only register in this chunk; whether it intentionally has no field macros or is defined elsewhere is unresolved here.
- `DPCSSYS_CR2_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL` continues beyond the end of the chunk, and subsequent raw-lane TX control registers begin in the next chunk.
