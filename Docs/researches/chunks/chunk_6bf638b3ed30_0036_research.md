# Chunk Research: chunk_6bf638b3ed30_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 85884-88323

## Scope

This chunk is a generated AMD DCN 3.2.0 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks, with `//REGISTER_NAME` comments delimiting register groups. There are no functions, structs, storage objects, runtime branches, or direct MMIO operations in this range.

The visible API is the generated macro namespace used by AMDGPU display code and register helpers that token-paste names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. This range contains 2,121 `#define` lines and 319 register comment lines. It starts inside `C20_PHY_CR0_LANEX_DIG_ANA_XF_RX_ANA_IQC_BYPASS_ADJUST_CLK`, then covers complete C20 PHY lane/raw-lane groups, and ends inside `C20_PHY_CR0_RAWLANEAONX_DIG_RX_STARTUP_CAL_ALGO_CTL_1`.

## APIs And Register Blocks

### LANEX analog RX tail

Lines 85884-86259 finish a `LANEX_DIG_ANA_XF_RX` analog receive section:

- `RX_ANA_IQC_DATA_OVRD` and `RX_ANA_IQC_DATA_ADJUST_CLK`: IQ correction data override values, enable bits, adjustment clock trigger, and self-clear disable bit.
- `RX_ANA_CAL_DAC_CTRL_EN`, `RX_ANA_LOOPBACK_CTRL`, and `RX_ANA_AFE_UPDATE_EN`: analog calibration DAC control, loopback clock/select/DCC controls, and AFE update control with override enable.
- `RX_ANA_DFE_SAMP_SEL`, `RX_ANA_BYP_SAMP_SEL`, and `RX_ANA_PHS_SAMP_SEL`: one-bit sampler selection read/control fields.
- `RX_TERM_CODE_OVRD_OUT` and `RX_TERM_CODE_CLK_OVRD_OUT`: termination-code override/status and clocked update fields.
- `RX_STAT_OUT_0`, `RX_STAT_OUT_1`, and `RX_STAT_IN_0`: analog RX status bits for deserializer, clocks, DCC, VREG, AFE, loopback, DFE, data rate, CDR/VCO, async reset, word clock, calibration result, scope data, and VCO counter.
- `RX_AFE_OVRD_IN_2`: CTLE zero and TIA bias override fields.
- `RX_ANA_CREG00` through `RX_ANA_CREG11`, plus `RX_ANA_CREG0_OVRD` and `RX_ANA_CREG1_OVRD`: analog control-register bitfields for sampler overrides, AFE rate, word clock, DCC/AFE enables, ACJT/CDR/VCO settings, VREG/ATB/CTLE/TIA controls, scan/test fields, and control-register override data.

The first two lines are the mask tail of `RX_ANA_IQC_BYPASS_ADJUST_CLK`; its comment and shift definitions are before this chunk.

### RAWLANEX TX PCS, firmware, IRQ, CTL, and PMA

Lines 86260-86792 define `C20_PHY_CR0_RAWLANEX_DIG_TX_*` register field macros:

- `TX_PCS_XF_LANE_OVRD_IN_0` and `TX_PCS_XF_LANE_IN_0`: lane loopback enables, lane link number, and link-number validity.
- `TX_PCS_XF_OVRD_IN_0` through `OVRD_IN_3`, `TX_PCS_XF_IN_0` through `IN_2`, `OVRD_OUT_0`, and `OUT_0`: transmit PCS override inputs/statuses for rate, symbol lock, training, reset, request/ack, powerdown, disable, data enable, display-logic idle, PHY ready, and PMA/PCS mode handshakes.
- `TX_PCS_XF_CNTX_CFG_0` through `CNTX_CFG_2`: context configuration values such as data rate, TX term control, TX powerdown, divider selections, output enable, VBOOST, TX preset, and link/lane numbering.
- `TX_FW_XF_OVRD_IN_0` through `OVRD_IN_2`, `TX_FW_XF_OVRD_OUT_0`, `TX_FW_XF_LANE_NUMBER`, `TX_FW_XF_IN_0`, and `TX_FW_XF_OUT_0`: firmware-facing TX override and status fields for PLL readiness, rate, powerdown, reset acknowledgements, TX disable/detect, lane XCVR mode, protection enable, termination control, and firmware power-up done.
- `TX_IRQ_CTL_*`: reset-return request, IRQ mask/enabled-flags registers, individual TX rate/reset/request/loopback/retune/term/lane-mode IRQ status registers, and matching clear registers.
- `TX_CTL_*`: FSM control, clock enable, off-channel continuous status, rate IRQ acknowledge, term code, firmware power-up done, and MPLLA/MPLLB restart calibration controls.
- `TX_PMA_XF_*`: PMA lane/supervisor overrides, PMA inputs/outputs, RTUNE controls, reference clock mode, PLL ready, pipe reset, and PMA mode fields.

These macros expose the software contract for TX lane setup, firmware mediation, interrupt handling, PMA handshakes, and PHY transmit calibration, but they do not encode the required sequencing.

### RAWLANEX RX PCS, firmware, IRQ, CTL, and PMA

Lines 86793-87512 define the corresponding `C20_PHY_CR0_RAWLANEX_DIG_RX_*` field macros:

- `RX_PCS_XF_OVRD_IN_0` through `OVRD_IN_4`, `RX_PCS_XF_IN_0` through `IN_3`, `OVRD_OUT_0`, and `OUT_0`: RX PCS rate, reset, request, powerdown, valid, adaptation, P-state, CDR lock, PMA status, term control, margining, and ready handshake fields.
- `RX_PCS_XF_CNTX_CFG_0` through `CNTX_CFG_8`: per-context RX data rate, powerdown, DFE enable, PLL selection, divider selections, equalizer/adaptation settings, lane configuration, loopback, continuous calibration, and margining options.
- `RX_FW_XF_OVRD_IN_0` through `OVRD_IN_2`, `RX_FW_XF_IN_0`, `RX_FW_XF_OVRD_OUT_0`, `RX_FW_XF_ADAPT_ACK`, `RX_FW_XF_ADAPT_FOM`, `RX_FW_XF_TXPRE_DIR`, `TXMAIN_DIR`, `TXPOST_DIR`, `RX_FW_XF_CLK_CTRL_0`, and `RX_FW_XF_OUT_0`: firmware-facing RX reset/request/rate/adaptation/margin controls and status.
- `RX_IRQ_CTL_*`: IRQ mask/enabled-flags registers and status/clear bits for reset, request, rate, P-state, adaptation request/disable, term control, and multiple margining events.
- `RX_CTL_*`: termination code, off-channel/adaptation status, adaptation mode/enable/override, PPM drift, CDR detection, PMA misc control, FOM values, reference errors, IQ left/right values, phase adjustment map/linear controls and update bits, margin deltas/status/error, FSM control, rate IRQ acknowledge, and IQ code read/write windows.
- `RX_PMA_XF_OVRD_OUT_0`, `RX_PMA_XF_IN_0`, and `RX_PMA_XF_OVRD_IN_0`: PMA-facing RX status and override fields, including valid, electrical idle, symbol lock, CDR lock, DFE enable, VCO done, and PHY ready.

This block is the largest functional surface in the chunk. It defines the bit layout for RX link setup, adaptation, margining, firmware handshakes, and IRQ clear/status handling.

### RAWLANEX FSM controls

Lines 87513-87897 cover `C20_PHY_CR0_RAWLANEX_DIG_FSM_*` registers:

- `FSM_OVRD_CTL`, `FSM_JMP_BANK`, and `FSM_CTL_0`: FSM reset/run/step/jump controls, state machine override, and memory-bank selection.
- `MEM_BREAKPOINT_0`, `MEM_BREAKPOINT_1`, `MEM_ADDR_MON`, and `STATUS_MON`: firmware/FSM breakpoint and status monitor fields.
- `FW_CFG_STAGE` and `FW_SCRATCH_0` through `FW_SCRATCH_11`: firmware configuration stage and scratch registers.
- `CR_LOCK`: control-register lock state.
- `FAST_*` controls: fast supervisor, TX common mode, RX detect, TX startup/powerup, RX startup/adapt/powerup/VCO/calibration/continuous-adapt fast paths.
- `SKIP_*` controls: one-bit skips for TX DCC rate/startup/continuous/range calibrations and many RX startup, continuous, DCC, IQ, AFE, DFE, PHS, SIGDET, VGEN, VGA, CTLE, ATT, buffer, full/half-rate, error, bypass, adaptation reload, and margining flows.
- `RX_CAL_STATUS`: RX calibration status bits for AFE, DFE, IQ delta, IQ, phase, DCC, SIGDET, VGEN, DCC data/bypass/phase, half/full-rate, error/bypass, VGA slicer, buffer, and range calibrations.

These macros model firmware/FSM control and diagnostic state. The field names imply many optional calibration/adaptation steps, but the actual state machine program and policy are outside this header.

### RAWLANEAONX TX firmware, SRAM, algorithm, and calibration

Lines 87898-88264 define always-on raw-lane TX firmware and calibration fields:

- `TX_FW_STATES_0` and `TX_FW_STATES_1`: monitor fields for CCA, reset, powerdown, setup, term, DCC calibration, power-up done, and RX detect states.
- `TX_MEM_BREAKPOINT_2` and `TX_SRAM_REC_*`: extra breakpoint and SRAM recorder controls, including max iteration, base/current address, iteration count, and enable.
- `TX_CCA_START_LOOP_CNT` and `TX_CCA_WAIT_CNT`: CCA loop/wait counters.
- `TX_STARTUP_ALGO_CTL_0`, `TX_CONT_ALGO_CTL_0`, and `TX_FAST_FLAGS_0`: algorithm skip and fast-path flags for DCC startup/continuous/rate/range calibration and TX power-up.
- `TX_TX_HP_PROT_EN_*`, `TX_LANE_XCVR_MODE_*`, `TX_INIT_PWRUP_DONE`, and `TX_OVRD_IN_0`: protection, lane transceiver mode, initial power-up done, and calibration override controls.
- `TX_MPLLA_DCC_*_BANK_0` through `BANK_3` and `TX_MPLLB_DCC_*_BANK_0` through `BANK_3`: per-bank DCC control-range, full-rate, and half-rate CM/differential calibration values for MPLLA and MPLLB.
- `TX_MPLLA_CAL_DONE_BANK_*`, `TX_MPLLB_CAL_DONE_BANK_*`, `TX_MPLLA_CAL_DONE`, `TX_MPLLB_CAL_DONE`, and `TX_CAL_DONE`: per-bank and aggregate calibration-done bits.
- `TX_DCC_CTRL_RANGE_CODE`, `TX_DCC_CODE`, `TX_DCC_DIFF_CODE`, `TX_DCC_CM_CODE`, `TX_CAL_BANK_SEL`, and `TX_IN_0`: selected/combined DCC codes, calibration bank selection, and TX disable input.

The repeated MPLLA/MPLLB banked fields indicate generated hardware tables. Consumers must keep bank selection, full/half-rate codes, and aggregate done bits consistent.

### RAWLANEAONX RX startup calibration start

Lines 88265-88323 begin the always-on raw-lane RX startup calibration controls:

- `RX_STARTUP_CAL_ALGO_CTL_0`: skip bits for RX AFE, reference, reference extension, ATT, VGA, VGA extension, CTLE, IQ, IQ delta, phase, phase extension, DFE, DFE extension, error, and bypass startup calibrations.
- `RX_STARTUP_CAL_ALGO_CTL_1`: skip bits for VGEN, SIGDET, VGA slicer, buffer, DCC startup/range/full-rate/half-rate/data/phase/bypass calibrations, DCC rate, DCC range rate, and IQC rate. The chunk ends after `SKIP_RX_DCC_PHASE_CAL_STARTUP_MASK`; the remaining masks for this register continue after the requested range.

## Control Flow

There is no executable C control flow in this chunk. Runtime control flow is indirect: AMDGPU display and PHY code includes this header, combines these field constants with matching register-offset macros, and uses generated register access helpers to read, set, clear, or poll fields.

The hardware flows represented by field names include:

- Analog RX adjustment and calibration: IQ correction overrides, AFE update, sampler selection, loopback, termination-code updates, analog CREG programming, and calibration status readback.
- TX bring-up and request flow: PCS/PMA/FW handshakes, rate and powerdown changes, resets, term-code programming, PLL readiness, DCC calibration, and lane mode transitions.
- RX bring-up and adaptation flow: rate/reset/request handshakes, DFE/adaptation enablement, P-state and term controls, CDR lock detection, IQ/phase adjustment programming, FOM/error collection, margining, and PMA status monitoring.
- IRQ flow: mask/enabled flag registers, per-event status bits, and per-event clear bits for TX and RX lane events.
- FSM/firmware flow: FSM run/step/jump, breakpoint/status observation, scratch/config stage exchange, fast-path enables, skip controls for calibration/adaptation stages, and calibration completion status.
- Always-on calibration flow: banked DCC values for MPLLA/MPLB, calibration done aggregation, startup/continuous algorithm skip controls, SRAM recorder state, and TX/RX startup calibration selection.

Ordering, polling, write-one-to-clear behavior, self-clearing semantics, and side effects are not enforced by these macros. Those rules must come from the consuming driver logic and hardware documentation.

## State

This chunk defines immutable compile-time constants. The runtime state represented by the constants falls into these groups:

- Configuration state: override enables/values, rate selections, powerdown modes, PLL selection, divider configuration, loopback controls, DFE/adaptation enables, margining modes, CREG analog settings, FSM fast/skip controls, and calibration bank selection.
- Handshake state: TX/RX reset/request acknowledgements, PMA/PCS/FW ready indicators, power-up done bits, PHY ready, PLL ready, CDR lock, term control, RX valid, symbol lock, and lane mode acknowledgement.
- Interrupt state: TX and RX IRQ masks/enabled flags, event status bits, clear bits, and rate IRQ acknowledgement controls.
- Calibration/adaptation state: RX AFE/DFE/IQ/phase/DCC startup and continuous calibration skip/status fields, TX MPLLA/MPLLB DCC bank values, calibration done bits, IQ/phase adjustment code windows, FOM values, reference errors, and margining status/error.
- Diagnostic state: FSM status, memory address monitor, firmware scratch registers, SRAM recorder address/iteration counters, CCA counters, analog status registers, VCO counter, scope data, and firmware state monitors.

All symbols are untyped preprocessor constants. Consumers must pair each mask and shift with the correct DCN 3.2.0 register address and use the appropriate register width and access semantics.

## Dependencies

- Depends on the matching DCN 3.2.0 register offset/header files for register addresses, instance bases, and related generated definitions.
- Depends on AMDGPU display register helper conventions that form macro names from register and field tokens, such as `REG_SET`, `REG_UPDATE`, `REG_GET`, or generation-specific mask/shift table macros.
- Depends on firmware/PHY driver code to interpret reset, request, calibration, adaptation, margining, and IRQ clear semantics. This header only names bit positions.
- Depends on generated ASIC register specifications for the C20 PHY CR0 `LANEX`, `RAWLANEX`, and `RAWLANEAONX` blocks. The dense repeated families should be regenerated from hardware source data rather than manually edited.
- Depends on adjacent chunks for complete boundary registers: the range begins after the start of `RX_ANA_IQC_BYPASS_ADJUST_CLK` and ends before the end of `RX_STARTUP_CAL_ALGO_CTL_1`.

## Risks

- Boundary incompleteness is significant. Lines 85884-85885 are only the final masks of `C20_PHY_CR0_LANEX_DIG_ANA_XF_RX_ANA_IQC_BYPASS_ADJUST_CLK`, while `C20_PHY_CR0_RAWLANEAONX_DIG_RX_STARTUP_CAL_ALGO_CTL_1` continues beyond line 88323.
- Generated macro names are easy to misuse because they carry both the hardware field name and the generated suffix. Fields whose semantic name includes `MASK`, `CLR`, `IRQ`, `OVRD`, or `EN` can be confused with generated mask macros or side-effecting registers.
- Many fields are control or clear bits with likely hardware side effects. Incorrect writes to reset, request, IRQ clear, calibration skip, FSM jump, self-clear-disable, or override-enable bits can disrupt PHY bring-up or hide link failures.
- Repeated banked and per-lane patterns create copy/paste risk. MPLLA/MPLLB banks, TX/RX IRQ pairs, skip controls, and PCS/FW/PMA handshakes compile normally even if a consumer selects the wrong bank, PLL, lane, or field.
- Analog and calibration fields are timing-sensitive. Bad CREG values, DCC codes, sampler choices, adaptation settings, or startup-skip settings may cause intermittent link training, margining, or display failures rather than deterministic build or probe failures.
- The constants use `L` integer literals and 16-bit-style masks in this range. Consumers doing ad hoc arithmetic must avoid sign, width, or truncation mistakes and should rely on existing register helpers.
- Manual edits to this generated header risk desynchronizing shift/mask definitions from offset headers, default-value headers, firmware expectations, and related DCN generation headers.

## Unresolved Cross-Chunk References

- `C20_PHY_CR0_LANEX_DIG_ANA_XF_RX_ANA_IQC_BYPASS_ADJUST_CLK` starts before this chunk. Its comment and `VAL`/`SELF_CLEAR_DISABLE`/reserved shift definitions are outside the requested range; this chunk only includes its final two masks.
- The preceding LANEX analog RX families, including `RX_SCOPE`, `RX_SLICER_CTRL`, `RX_ANA_IQ`, and `RX_ANA_IQC_BYP_OVRD`, are visible immediately before this chunk and provide context for the IQC adjustment/data override fields.
- `C20_PHY_CR0_RAWLANEAONX_DIG_RX_STARTUP_CAL_ALGO_CTL_1` continues after line 88323 with `SKIP_RX_DCC_BYPASS_CAL_STARTUP_MASK`, `SKIP_RX_DCC_CAL_RATE_MASK`, `SKIP_RX_DCC_RANGE_CAL_RATE_MASK`, `SKIP_RX_IQC_CAL_RATE_MASK`, and the reserved mask.
- `C20_PHY_CR0_RAWLANEAONX_DIG_RX_STARTUP_ADAPT_ALGO_CTL_0` begins after this chunk and likely continues the RX startup/adaptation skip-policy family.
- Runtime sequencing for TX/RX IRQ handling, firmware/FSM control, PHY power-up, DCC calibration, RX adaptation, margining, and analog CREG programming must be resolved in the AMDGPU display/PHY consumers of these generated macros.
