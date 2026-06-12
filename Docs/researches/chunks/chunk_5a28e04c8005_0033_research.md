# Chunk Research: chunk_5a28e04c8005_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 76275-78716

## Scope

This chunk is a generated AMD DPCS 4.2.0 shift/mask header segment. It contains C preprocessor constants only: no functions, structs, enums, runtime branches, or executable statements. The exported API is the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macro namespace used by AMDGPU/DC register-access code to pack and unpack hardware register fields.

The range contains 2,073 visible `#define` lines: 1,034 `__SHIFT` constants and 1,039 `_MASK` constants. The mismatch is caused by the chunk starting in the mask half of an already-open register, `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`. By prefix, the visible macro definitions are distributed as 221 `RAWLANE3`, 444 each for `RAWAONLANE0`, `RAWAONLANE1`, `RAWAONLANE2`, and `RAWAONLANE3`, and 76 for the beginning of `RAWAONLANEX`.

## APIs And Register Field Constants

The first visible lines finish `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`, exposing masks for RX PMA PWM clock and termination-control override fields. The remainder of the `RAWLANE3` section covers:

- PMA/MPHY overrides: PWM enable, PWM clock select, async enable, and RX IQ phase-adjust override output.
- TX control fields: TX FSM wait and RX-detect permission in P2/P1/P0S/P0, TX clock enable/select and async beacon wait, DCC continuous-status enable, OCLA FSM enable, and UPCS OCLA data/clock enables.
- RX control fields: RX control FSM enable, rate-change-in-P1, LOS mask count, RX data-enable override count, internal reference tracking count, OFFCAN/adaptation continuous-status enables, and RX UPCS OCLA data/clock enables.
- PCS ATE and override fields: RX ATE rate/width/pstate/LPD and RX-to-TX parallel loopback overrides; TX ATE pstate/LPD/width/rate/MPLL/async overrides; DETRX, VBOOST, IBOOST, beacon, TX-to-RX serial loopback, and async-data overrides; master MPLL loop controls; RX adaptation/eye monitor/AFE overrides; RX VBOOST/IBOOST request overrides; RX PMA reserved override values; TX PCIe calibration request and TX state overrides.

The `RAWAONLANE0` through `RAWAONLANE3` sections repeat the same always-on raw-lane digital field layout for four concrete lanes. Each lane exposes analog, adaptation, calibration, and status surfaces:

- AFE/CTLE/DFE offset registers: ATT and CTLE IDAC offsets; DFE summer, phase, data high/low, bypass, and error VDAC offsets; even/odd reference levels; linear and mapped phase-adjust values; and IQ phase adjustment.
- RX adaptation readbacks: IQ, ATT, VGA, CTLE boost/pole, DFE taps 1 through 5, adaptation FOM, adaptation done, and generic adaptation-control words `ADPT_CTL_0` through `ADPT_CTL_7`.
- Lane and PLL status/control: MPLLA/MPLLB coarse tune, init power-up done including PH2 power-up done, lane common-calibration MPLL and RCAL init/done flags, MPLLA/MPLLB disable bits, and MPLL bandgap timing/delay controls.
- Fast-path control flags: `FAST_FLAGS` for startup, adaptation, AFE/DFE/bypass/reference/IQ calibration, supervisor, TX common mode, RX detect, RX power-up, RX VCO wait, and RX VCO calibration; `FAST_FLAGS_2` for continuous calibration/adaptation, TX/RX DCC, VPHUD/VREF, RTUNE skip, and RX signal-detect calibration.
- TX/RX and signal-detect controls: TX/RX disable overrides, RX LOS mask count, signal-detect filter/isolation controls, RX PMA squelch/vref/termination/signal-detect override outputs, signal-detect calibration thresholds and HF/LF code values, signal-detect output overrides/inputs, and RX signal-detect filter-counter configuration.
- Calibration and DCC storage: VREFGEN enable, IOFF/ICONST/VREFGEN calibration codes, RX DCC ICM/IDF/QCM/QDF code pairs for banks 0 and 1, TX DCC bank address/data, TX DCC continuous enable, and TX DCC config.
- Firmware and lane mode fields: firmware memory/adaptation/calibration config words, lane transceiver mode override/input fields, stats bits for RX VREFGEN master and RX PMA squelch output, slicer even/odd controls, and TX/RX DCC config words.

The final section starts the generic `RAWAONLANEX` lane-template namespace. Within this chunk it covers only the early portion of that template: AFE/CTLE IDAC offsets, RX adaptation IQ/FOM, DFE summer/phase/reference/phase-adjust/data/bypass/error offsets, and stops at the complete `DPCSSYS_CR3_RAWAONLANEX_DIG_DFE_ERROR_ODD_VDAC_OFST` register. The next `RAWAONLANEX` register, `RX_IQ_PHASE_ADJUST`, begins after the requested range.

## Control Flow

There is no runtime control flow. The effective flow is declarative and generated:

1. A comment names a register block.
2. One or more `__SHIFT` macros assign bit positions for the register's fields.
3. Matching `_MASK` macros define the unshifted bit masks for those fields.
4. The pattern repeats across lane instances and across lane-template aliases.

External driver code supplies all actual control flow: it includes this header, selects the matching register address from the paired offset header, reads or writes a register through AMDGPU access helpers, and uses these constants to isolate or compose fields.

## State

This header does not allocate or mutate software state. It encodes compile-time knowledge about hardware state layout:

- `RAWLANE3` macros describe CR3 raw lane 3 PCS/PMA/TX/RX control and test/override fields.
- `RAWAONLANE0` through `RAWAONLANE3` describe four concrete always-on raw-lane digital instances with identical field schemas.
- `RAWAONLANEX` describes a generic or indexed lane-X always-on raw-lane view, separate from the concrete lane-numbered symbols.
- Most registers are 16-bit field maps with reserved high bits represented explicitly by `RESERVED_*` shift/mask constants.
- Full-register or byte-sized data fields use simple `data`, `DATA`, `VAL`, or `ADDR` fields, commonly masked as `0x000000FFL`, `0x0000FFFFL`, or lane-specific narrower values.

The hardware state represented by these fields is low-level PHY/display-link state: PMA/PCS overrides, RX adaptation results, DFE and analog calibration codes, signal-detect thresholds, DCC calibration banks, firmware configuration words, PLL/common-calibration status, and lane enable/disable overrides.

## Dependencies

This chunk depends structurally on the rest of `dpcs_4_2_0_sh_mask.h` for the include guard, generated file context, and adjacent register groups. The first visible register starts before line 76275, so the heading and shift definitions for `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN` are in the previous chunk.

The matching address/index API is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`. Cross-checks show corresponding offset macros such as `ixDPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN` at `0x336a`, `ixDPCSSYS_CR3_RAWAONLANE0_DIG_AFE_ATT_IDAC_OFST` at `0x4000`, and `ixDPCSSYS_CR3_RAWAONLANEX_DIG_AFE_ATT_IDAC_OFST` at `0x7000`.

Runtime consumers are outside this chunk in AMDGPU display/PHY code. Those consumers provide register I/O helpers, hardware sequencing, locking, lane selection, and any abstraction that token-pastes or tables these generated macro names. The masks and shifts alone do not describe access permissions, reset values, side effects, or legal programming order.

## Risks And Edge Cases

- Boundary incompleteness at the start: lines 76275-76279 are only the final masks for `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`; its comment and all shift macros are before this chunk.
- Repetition across `RAWAONLANE0` through `RAWAONLANE3` is intentional. Mixing a mask from one lane prefix with an offset from another lane prefix will compile but target the wrong hardware lane.
- `RAWAONLANEX` is not a duplicate of a numbered lane. It is a separate generic/indexed lane namespace in the offset map; substituting it for `RAWAONLANE0-3` can select a different register aperture.
- Many fields directly control PHY calibration and override behavior. Incorrect values in DFE offsets, RX adaptation taps, signal-detect thresholds, DCC codes, MPLL disable bits, or TX/RX disable overrides can affect link training and stability without producing obvious compile-time or software-level errors.
- Reserved fields are explicitly named and masked. Register writes should preserve reserved bits according to the caller's read/modify/write discipline rather than assuming zero is always harmless.
- Several fields use generic names such as `data`, `VAL`, `ADDR`, `ENABLE`, or `EN`. These are only meaningful when paired with the full register prefix; any generated abstraction must retain the complete register namespace.
- Numeric masks are dense and visually repetitive. Manual edits or copy/paste repairs are high risk because wrong masks often remain syntactically valid and may only fail on specific link modes or lane instances.

## Unresolved Cross-Chunk References

- Lines before 76275 contain the start of `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`, including the register comment and shift definitions for PWM word clock, PWM data, PWM clock, termination control, and reserved bits.
- Earlier chunks contain the preceding `RAWLANE3` PCS/PMA definitions and the broader CR3 raw-lane context before the PMA MPHY override group.
- Lines after 78716 continue the `RAWAONLANEX` lane-template sequence with `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_IQ_PHASE_ADJUST`, MPLL coarse tune, power-up/adaptation/fast-flag/control/status/signal-detect/DCC/firmware/lane-mode fields.
- The paired `dpcs_4_2_0_offset.h` header must be researched with this chunk to map every field group to its actual register index.
- Actual use sites, register helper macros, sequencing constraints, and hardware reset/access semantics are outside this generated header.
