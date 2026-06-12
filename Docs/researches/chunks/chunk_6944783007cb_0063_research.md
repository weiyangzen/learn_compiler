# Chunk Research: chunk_6944783007cb_0063

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 151542-153956

## Scope

This chunk is a generated AMD DCN 3.2.0 shift/mask header slice for C20 PHY CR2 lane/raw-lane register fields. It contains only preprocessor constants and register-group comments: 2,146 `#define` lines plus `//REGISTER` grouping comments. There are no functions, structs, enums, storage objects, includes, preprocessor conditionals, or executable statements in the requested range.

The range begins at a complete register group, `C20_PHY_CR2_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_3`, and continues through CR2 lane RX adaptation, RX statistics, RX IQ correction, RX analog crossbar fields, raw-lane TX/PCS/FW/IRQ/control fields, raw-lane RX PCS/FW/IRQ fields, and raw-lane RX control/margin fields. It ends inside `C20_PHY_CR2_RAWLANEX_DIG_RX_CTL_RX_MARGIN_ERROR`: only the two shift definitions are in this chunk, while that register's mask definitions follow after line 153956.

## APIs And Data Contract

The exported API is the generated macro namespace used by AMDGPU/DC register access helpers. Each hardware field is represented by paired constants:

- `REGISTER__FIELD__SHIFT`: low-bit position of `FIELD` within `REGISTER`.
- `REGISTER__FIELD_MASK`: already-positioned mask for `FIELD`.

Representative visible pairs include:

- `C20_PHY_CR2_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_3__DFE_EN__SHIFT` and `_MASK`, defining a multi-bit DFE adaptation enable mask.
- `C20_PHY_CR2_LANEX_DIG_RX_ADPTCTL_RST_ADPT_CFG__RST_ADPT_TAP1__SHIFT` and `_MASK`, defining one adaptation reset bit.
- `C20_PHY_CR2_LANEX_DIG_RX_STAT_STAT_CNT_0__STAT_CNT__SHIFT` and `_MASK`, defining a statistic counter field.
- `C20_PHY_CR2_RAWLANEX_DIG_TX_IRQ_CTL_TX_RATE_IRQ__TX_RATE_IRQ__SHIFT` and `_MASK`, defining a raw-lane TX rate interrupt bit.
- `C20_PHY_CR2_RAWLANEX_DIG_RX_CTL_PPM_DRIFT__RX_PPM_DRIFT__SHIFT` and `_MASK`, defining an RX PPM drift readback field.

Consumer code is expected to combine these constants with companion register address macros from generated offset/address headers and with AMD register helpers that paste register and field tokens together. This chunk supplies bit layout only; it does not define register addresses or access methods.

## Register Families Covered

The first major family is `C20_PHY_CR2_LANEX_DIG_RX_ADPTCTL_*`. It covers RX adaptation configuration, reset, status, and analog-adaptation support fields:

- `ADPT_CFG_3` through `ADPT_CFG_12` expose CTLE, VGA, ATT, DFE, eye-height/eye-horizontal, TGG, threshold, update-gain, initialization-error, sample, direction, and adaptation mode controls.
- `RST_ADPT_CFG` and `ADPT_RESET` expose reset bits for ATT, VGA, CTLE boost/pole/zero, DFE taps, RX DCC, AFE rate, VCM adjustment, and AFE bias controls.
- Status registers expose adapted ATT/VGA/CTLE/DFE tap codes, `ASM1_DONE`, state fields, and DAC control state.
- VDAC/IDAC offset registers cover DFE data, error, bypass, RX DCC phase/data/bypass differential/common-mode offsets, slicer controls, and odd/even error slicer levels.
- `RX_FAST_FLAGS` and later adaptation config fields expose fast flag bits, divider/sample controls, PAM enable, adaptation ramping, and additional TGG/error initialization fields.
- `SSM_SSM_CFG_0` through `SSM_SSM_CFG_4` and `SSM_FINAL_CODE` expose signal-strength or sampling-state-machine threshold, offset, count, mode, delta, enable, and final-code fields.

The second family is `C20_PHY_CR2_LANEX_DIG_RX_STAT_*`. It defines RX statistic/match machinery:

- Load-value, data-mask, match-control, statistic-control, and sample-count fields.
- Statistic counters `STAT_CNT_0` through `STAT_CNT_6`, including counter overflow flags.
- Calibration comparison clock control, extended load values, match controls 2-6, `STAT_STOP`, `STAT_CNT_N_SHD`, and `SMPL_CNT2`.

The third family is lane RX IQ correction and analog crossbar metadata:

- `RX_IQC_CTL_RESET_ADJUST`, `CONFIG`, and `STAT` define IQC reset, bypass, 2D calibration, continuous update, adjustment, and status fields.
- `C20_PHY_CR2_LANEX_DIG_ANA_XF_RX_*` groups expose RX override outputs, power override outputs, signal-detect calibration, VCO override, calibration mux, VDAC range, DAC control, AFE override inputs, scope, slicer, IQ/IQC bypass/data controls, analog calibration DAC control enable, loopback, AFE update enable, DFE/bypass/phase sample selection, termination-code override, status in/out, AFE override extension, analog CREG00-CREG11 fields, and CREG override registers.

The fourth family switches to `C20_PHY_CR2_RAWLANEX_DIG_TX_*` raw-lane TX-facing fields:

- TX PCS/FW crossbar override/input/output fields cover reset, width, rate, clock enable/ready, data enable, low-power detect, request/ack, P-state, TX electrical-idle, PLL hold, rate done, loopback, context config, and lane numbering.
- TX IRQ control groups expose reset-return request, IRQ masks/enables, individual IRQ/status and clear fields for TX rate/reset/request, RX-to-TX parallel loopback enable/disable, RTUNE, TX termination control, and lane transceiver mode.
- TX control and PMA crossbar groups expose FSM IRQ enables, clock control, off-cancel continuous status, rate IRQ acknowledgement, termination code, firmware power-up done, MPLL restart calibration controls, PMA lane/supervisor override/input/output fields, and lane RTUNE control.

The fifth family covers `C20_PHY_CR2_RAWLANEX_DIG_RX_*` raw-lane RX fields:

- RX PCS/FW crossbar groups expose override inputs, reset/width/rate/clock/data-enable/request/P-state/DFE-bypass/signaldetect controls, input/output state, rate done, adaptation ack/FOM, TX pre/main/post direction fields, clock controls, and context config registers.
- RX IRQ groups expose masks/enables and individual IRQ/status/clear registers for reset, request, rate, P-state, adaptation request/disable, termination control, margin IQ/VDAC start, margin error clear, margin init/finish/global status.
- RX control groups expose termination code, off-cancel and adaptation continuous status, adaptation mode/select/enables, PPM drift and valid flag, CDR detect state, PMA miscellaneous controls, adaptation FOM/readback, even/odd reference errors, IQ left/right positions, phase-adjust linear/map values, update values, margin IQ/VDAC delta, and margin status/error metadata through the split final group.

## Control Flow

There is no local runtime control flow. The only ordering is the generated register-map order. Runtime behavior occurs outside this chunk when driver code includes this header and expands a register field token into the shift/mask constants while reading, writing, or read-modify-writing the associated hardware register.

The implied external flow is:

1. Consumer code selects a DCN 3.2.0 C20 PHY CR2 lane or raw-lane register address from a companion header.
2. A register helper expands the selected field token to this header's `__SHIFT` and `_MASK` constants.
3. The helper packs, extracts, sets, or clears the bitfield.
4. Hardware side effects occur in RX adaptation, statistics, IQ correction, analog PHY, TX/RX firmware interface, interrupt, control, or margining blocks.

This chunk does not encode sequencing, polling, delays, lock ordering, write-one-to-clear behavior, or read-only versus writable access policy.

## State And Data Effects

The chunk does not allocate or mutate software state. It models hardware register layout as compile-time constants.

Hardware state represented by the names includes RX equalization/adaptation state, CTLE/VGA/ATT/DFE tap codes, slicer and VDAC/IDAC offsets, DCC and IQ correction state, statistic counters, analog override/calibration state, raw-lane TX/RX firmware handshakes, raw-lane PCS/PMA control state, IRQ mask/status/clear bits, CDR/PPM readback, adaptation FOM/reference-error readback, phase-adjust values, and RX margining state.

Many fields are single-bit enables or status flags, but several are packed multi-bit values such as CTLE enable masks, DFE tap fields, sample counts, statistic counters, adaptation codes, VCO/AFE/DAC controls, context configuration fields, PPM drift, FOM, and margin deltas. Correct use depends on preserving reserved bits and applying the already-shifted mask consistently with the matching shift.

## Dependencies

- The surrounding `dcn_3_2_0_sh_mask.h` header provides the include guard, license context, and adjacent register groups. This chunk is not independently includable.
- Companion generated DCN 3.2.0 address/offset headers are needed to map these field macros to concrete registers. This file provides field positions only.
- AMDGPU/DC register helpers such as `REG_SET`, `REG_GET`, `REG_UPDATE`, `FN`, `FD`, or CGS-style field helpers are the likely consumers of the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming contract.
- Hardware register semantics are externally defined by the DCN 3.2.0/C20 PHY register specification or generator input. The header names suggest side effects, but do not prove access type, reset values, sticky behavior, or legal programming sequences.
- Cross-file consistency matters with other generated C20 PHY register headers because CR0/CR1/CR2/lane/raw-lane blocks repeat similar field patterns with different register prefixes.

## Risks And Invariants

- The final register group is split. `C20_PHY_CR2_RAWLANEX_DIG_RX_CTL_RX_MARGIN_ERROR__VAL_MASK` and `__RESERVED_15_6_MASK` are after line 153956, so this chunk alone has unpaired shift definitions at its end.
- Generated shift/mask pairs must remain synchronized. A mismatched shift or mask can silently write adjacent PHY bits or decode status incorrectly.
- Reserved fields are explicitly defined. Consumer code should preserve reserved bits unless an authoritative hardware sequence says otherwise.
- Override-enable and override-value fields appear throughout the analog, PCS, PMA, and firmware crossbar groups. Enabling an override without its intended value can alter reset, power, clock, loopback, lane rate, P-state, termination, EQ, signal-detect, or adaptation behavior.
- IRQ status and clear registers use similar names but different suffixes. Confusing `*_IRQ`, `*_IRQ_CLR`, `IRQ_MASK`, and `IRQ_EN_FLAGS` can leave interrupts masked, uncleared, or spuriously acknowledged.
- Status/readback fields such as adaptation codes, statistic counters, `DONE`, `ACK`, `FOM`, PPM drift, margin status, and error fields may be read-only, sticky, latched, or self-clearing. This access policy is not encoded here.
- RX adaptation, DCC/IQC, CDR, margining, and analog calibration fields likely require hardware-specific ordering. Treating field masks as independent safe toggles is risky in consumer code.
- Macro namespace is global after inclusion. Including incompatible generated ASIC-family headers in the same translation unit can produce duplicate macro definitions or select field layouts for the wrong hardware generation.

## Unresolved Cross-Chunk References

- The preceding chunk contains `C20_PHY_CR2_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0` through `ADPT_CFG_2` and the preceding RX DPLL frequency-bound context. Those earlier adaptation timing/pattern fields are needed for a complete view of the CR2 lane RX adaptation-control block.
- The next chunk is needed to complete `C20_PHY_CR2_RAWLANEX_DIG_RX_CTL_RX_MARGIN_ERROR`, specifically the mask definitions for `VAL` and `RESERVED_15_6`, and to continue the raw-lane RX control block after the margin-error register.
- Companion address/offset header chunks are needed to locate every register described here.
- Consumer driver code is needed to determine which fields are actively used for DCN 3.2.0 link bring-up, PHY calibration, adaptation, interrupt handling, loopback, statistics, and RX margining.
- The generator input or hardware specification is needed to validate reset values, access widths, signedness of fields such as drift/error/delta values, and write-clear or sticky-status semantics.
