# Chunk Research: chunk_ca42f3a78536_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 52439-54829

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header slice. It contains C preprocessor constants only: no functions, types, storage, include directives, or runtime statements. The visible API is the set of `#define` names that encode a register, field, and whether the value is a field shift or an already-positioned bit mask.

The range contains 2,106 `#define` lines: 1,054 `__SHIFT` constants and 1,052 `_MASK` constants. The imbalance is expected from the chunk boundaries. The first three visible lines are masks for `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL_1`, whose corresponding shifts are in the previous chunk, and the final visible register `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1` continues with additional masks after line 54829.

At a high level, the chunk covers the tail of CR2 common digital controls, a complete CR2 `RAWLANE0` digital lane block, and most of the corresponding CR2 `RAWLANE1` digital lane block through the middle of its ATE TX override register.

## APIs And Macro Surface

The public interface is a token-pasting-friendly bitfield contract:

- `REGISTER__FIELD__SHIFT` gives the field low-bit position.
- `REGISTER__FIELD_MASK` gives the field mask in its final register position.

Visible common-register groups include:

- `DPCSSYS_CR2_RAWCMN_DIG_MPLL_STATE_CTL`, with MPLL off/force-on timing, MPLLA/MPLLB state, bank select, and override-output-enable fields.
- Common calibration, SRAM, OCLA, support analog override, PCS/FW ID, RTUNE readback, SRAM boot-loader, power-gating, supply, VREF, resistance, reference-range, and miscellaneous configuration fields.
- Per-lane RTUNE arrays for RX, TXDN, and TXUP values indexed 0 through 7.

The `RAWLANE0` and `RAWLANE1` groups expose repeated lane-local APIs. Both lanes include:

- PCS crossbar TX/RX override input, PCS input/output, ATE override, equalization override, termination control, phase-2 calibration, lane number, reserved, and loopback-related fields.
- FSM controls and monitors for fast RX startup/adapt/AFE/DFE/reflvl/IQ/VCO/calibration states, common calibration status, flags, lock, TX DCC, OCLA, TX EQ update, and RX IQ phase offset.
- IRQ status, clear, and mask registers for RX/TX reset and request, RX rate/P-state/adaptation, phase-2 calibration, lane transceiver mode, loopback, and DCC-on-demand events.
- PMA crossbar lane/supply/TX/RX/MPHY override and status fields, including TX EQ coefficients, clock/data enables, termination controls, VBOOST/IBOOST, beacon, async, PWM, and adaptation map overrides.
- TX/RX control registers for FSM enable, clock selection, wait timing, LOS/data-enable override delays, continuous DCC/offcan/adapt status, and UPCS OCLA visibility.
- ATE RX/TX override registers that force rate, width, P-state, low-power detect, MPLL selection/state, async enables/data, detect-RX request, VBOOST, IBOOST, beacon, and serial/parallel loopback controls.

`RAWLANE0` is complete within this line range through `DPCSSYS_CR2_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN_2`. `RAWLANE1` is visible from `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_TX_OVRD_IN` through the first masks of `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1`.

## Control Flow

There is no local runtime control flow. This header contributes compile-time constants used by AMDGPU display/DPCS register access code.

The implied external flow is:

1. Driver code selects a DPCS CR2 common or lane register by name using companion address/offset metadata.
2. Register helper macros expand field tokens into the `__SHIFT` and `_MASK` constants from this file.
3. The helper packs, extracts, or read-modify-writes a hardware register value.
4. Hardware state changes in the MPLL, PCS, PMA, FSM, IRQ, TX control, RX control, or ATE path represented by the chosen field.

The source ordering is structural rather than procedural: common CR2 definitions first, then `RAWLANE0` PCS/FSM/IRQ/PMA/TX/RX/ATE definitions, then the same sequence for `RAWLANE1` until the chunk ends.

## State Model

The chunk describes hardware register state and does not allocate or mutate software state.

Important state families represented by these fields include:

- Common MPLL and analog state: MPLLA/MPLLB state and bank select, force/off timing, RTUNE request and values, SRAM initialization/boot-loader state, power-gating overrides, supply power-good/iso/clock/reset overrides, VREF stats, resistance tuning, and reference clock range.
- Lane PCS state: TX/RX resets, requests, data enable, low-power detect, P-state, rate, width, loopback enable, EQ requests, TX coefficient direction, RX adaptation acknowledgement/FOM, and lane numbering.
- Lane FSM state: override control, memory address monitor, status monitor, fast-calibration state outputs, continuous calibration/adaptation flags, common calibration status, CR lock, TX DCC flags/status, and TX EQ update state.
- IRQ state: sticky or event-like status bits, corresponding clear bits, and mask bits for RX/TX events, adaptation events, PH2 calibration events, loopback, transceiver mode, and DCC on-demand.
- PMA state: TX/RX analog and digital override values/enables, termination, PWM, async, VBOOST/IBOOST, beacon, TX EQ pre/main/post coefficients, detect-RX, calibration state, and adaptation map override.
- TX/RX controller state: lane FSM enable, clock enable/source, wait timers, LOS mask counts, RX data-enable override timing, continuous offcan/adapt/DCC enable status, and OCLA probe enable state.
- ATE/test state: forced rate/width/P-state/LPD, master MPLL state override, TX/RX async override, detect-RX, VBOOST/IBOOST, beacon, and lane serial/parallel loopback overrides.

Most field widths are 16-bit-register style masks with `L`-suffixed literals. Consumers must treat masks as already shifted. A paired shift/mask mismatch would corrupt adjacent bits even though the C compiler would still accept the macro definitions.

## Dependencies And Integration

This chunk depends on the rest of `dpcs_4_2_2_sh_mask.h` for the include guard, license/header context, and adjacent incomplete register definitions. It also depends on companion generated DPCS 4.2.2 address/offset headers for the actual register addresses; this shift/mask file alone cannot identify MMIO or indirect register locations.

Expected consumers are AMDGPU display/DPCS register helpers that paste register and field tokens into names matching this header. Typical helper families in AMD display code use field `SHIFT` and `MASK` constants to implement set/get/update operations. This chunk therefore must stay synchronized with:

- DPCS 4.2.2 offset/address headers for the same register names.
- Any register-list tables that enumerate CR2 common, `RAWLANE0`, and `RAWLANE1` DPCS registers.
- Hardware register specifications or generator input that define access permissions, reset values, side effects, and reserved fields.
- Neighboring lane chunks, because lane 0 and lane 1 are repeated patterns and later chunks likely continue lane 1 and subsequent lane/register blocks.

## Risks

- Incorrect masks or shifts silently misprogram hardware. This file has no assertions that masks match shifts or that fields do not overlap.
- The range starts and ends inside register definitions, so chunk-local review cannot validate completeness for `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL_1` or `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1`.
- Generated repeated lane blocks are vulnerable to instance-specific generation errors: a bad `RAWLANE1` macro could affect only lane 1 while analogous `RAWLANE0` definitions remain correct.
- Reserved fields are explicitly masked. Consumers should preserve or write documented reset values for reserved bits; this header does not encode which reserved fields are safe to write.
- Clear/status fields such as IRQ clear registers, adaptation flags, lock/status fields, DCC flags, and calibration status may be sticky, write-one-to-clear, read-only, or self-clearing in hardware. Those access semantics are not represented by shift/mask constants.
- Override-enable and override-value fields must be programmed coherently. Enabling overrides without the intended paired value can affect reset, P-state, rate/width, MPLL, PMA analog controls, TX/RX data paths, or loopback state.
- Power, reset, calibration, and clock fields likely require ordering and delays in consumer code. This header exposes independent bitfields but does not describe safe sequencing.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL_1` group comment and earlier fields. This range only includes `TX_PWM_CLK_EN_OVRD_VAL_MASK`, `TX_PWM_CLK_EN_OVRD_EN_MASK`, and `RESERVED_15_13_MASK` from that register.
- The next chunk is needed for the remaining `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1` masks: lane TX-to-RX serial loopback override value/enable, TX async data override value/enable, and the reserved high-bit mask.
- The next chunk is also needed for subsequent `RAWLANE1` groups beginning with `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_MASTER_MPLL_LOOP` and the rest of lane 1 ATE RX/TX auxiliary definitions.
- Register addresses, reset values, access permissions, and write-one-to-clear semantics are outside this chunk and must be resolved from companion generated offset headers or the hardware register source used to generate this file.
- Runtime users and sequencing constraints are not visible here. The chunk cannot prove how AMDGPU display code orders MPLL state changes, lane power/reset transitions, IRQ clearing, adaptation, calibration, or loopback programming.
