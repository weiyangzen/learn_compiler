# Chunk Research: chunk_c4ce2d909950_0057

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 137009-139456

## Scope

This chunk is a generated-style AMD DCN 4.1.0 register field mask header slice for DPCSSYS CR3 raw lane and always-on lane registers. It contains preprocessor constants only: `__SHIFT` bit positions and `_MASK` values for 16-bit register fields. There are no functions, structs, branches, loops, storage definitions, or direct MMIO accesses in this range.

The requested range spans 2,448 source lines. It contains 2,128 `#define` lines and 320 register comment markers. The slice begins mid-register in `DPCSSYS_CR3_RAWLANE2_DIG_PMA_XF_MPHY_OVRD_IN`, covers the rest of rawlane2 PMA/PCS/TX/RX control definitions visible here, then covers a large rawlane3 PCS/FSM/IRQ/PMA/TX/RX control block, followed by always-on analog lane definitions for `RAWAONLANE0`, `RAWAONLANE1`, and the start of `RAWAONLANE2`.

## APIs And Macro Surface

The exposed API is the AMDGPU generated register-field naming convention:

- `DPCSSYS_CR3_<lane/block/register>__<field>__SHIFT` gives the low bit position of a field.
- `DPCSSYS_CR3_<lane/block/register>__<field>_MASK` gives the raw mask for that field.
- `//DPCSSYS_CR3_<register>` comments group the following field constants by hardware register but do not define C symbols.

Major macro groups visible in this chunk:

- `RAWLANE2_DIG_PMA_XF_*`, `DIG_TX_CTL_*`, `DIG_RX_CTL_*`, and `DIG_PCS_XF_ATE_*` tail definitions for PWM/MPHY overrides, TX/RX FSM controls, LOS/data-enable timers, continuous calibration status, ATE override fields, MPLL loop controls, RX valid override, and TX override input 2.
- `RAWLANE3_DIG_PCS_XF_*` definitions for TX/RX override inputs, PCS inputs/outputs, lane number, reserved registers, ATE overrides, RX equalization/termination/phase calibration, RX adaptation ACK/FOM, and TX pre/main/post cursor direction fields.
- `RAWLANE3_DIG_FSM_*` definitions for FSM override/jump control, memory address/status monitoring, fast RX/TX calibration shortcut bits, common calibration status, continuous adaptation flags, register/memory locks, DCC flags/status, OCLA enable bits, TX EQ update status, RCAL/MPLL common calibration status, and RX IQ phase offset.
- `RAWLANE3_DIG_IRQ_CTL_*` definitions for RX/TX reset, request, rate, pstate, adaptation, lane mode, phase-2 calibration, loopback, and DCC on-demand interrupt status/clear registers plus aggregate IRQ mask registers.
- `RAWLANE3_DIG_PMA_XF_*`, `DIG_TX_CTL_*`, `DIG_RX_CTL_*`, and `DIG_PCS_XF_ATE_*` definitions for lane/MPLL override, supervisor state, TX/RX PMA handshakes, RTUNE, MPHY PWM/async overrides, TX/RX FSM timing/control, and ATE PCS overrides.
- `RAWAONLANE0_DIG_*` and `RAWAONLANE1_DIG_*` analog always-on lane definitions for AFE/CTLE IDAC offsets, RX adaptation values, DFE offset/reference values, phase adjust, MPLL coarse tuning, power-up done, fast flags, slicer controls, common calibration status, adaptation control words, MPLL disable, RX/TX disable overrides, LOS/sigdet controls, PMA status, RX PMA override outputs, signal-detect calibration codes, RX VREFGEN, calibration code registers, RX DCC calibration code banks, TX DCC bank address/data/control, firmware config words, lane transceiver mode, and TX/RX DCC bypass controls.
- `RAWAONLANE2_DIG_*` begins at the end with AFE ATT/CTLE offset, RX IQ adaptation, RX adaptation FOM, and the first `DFE_SUMMER_ODD_IDAC_OFST__DATA__SHIFT` constant.

## Control Flow

There is no runtime control flow in this chunk. The operational relationship is compile-time substitution: translation units include this header and pass these constants to generated register field helpers or read/modify/write code elsewhere in AMDGPU DCN.

Within the data itself, each register block follows a predictable layout:

1. A comment names the register.
2. Field `__SHIFT` constants are listed in increasing bit order.
3. Matching `_MASK` constants usually follow in the same field order.

The chunk contains many duplicated layouts across lanes. For example, rawlane3 repeats the same high-level TX/RX PCS, PMA, TX control, RX control, and ATE groups that are visible for rawlane2. Likewise, the always-on lane0 and lane1 groups are nearly parallel, with lane2 starting at the range boundary. Consumers must still pair lane-specific masks with the matching lane-specific address macros; the C preprocessor does not enforce that relationship.

## State And Data Semantics

This header slice defines no mutable C state. It describes hardware state encoded in 16-bit DPCSSYS CR3 registers.

Visible rawlane state domains include:

- PCS request/reset/ack handshakes, power state, low-power detect, width/rate selection, MPLL A/B selection and state, DETRX request/results, TX/RX data enable, async data/enable controls, and TX/RX serial or parallel loopback enables.
- RX adaptation controls and status: AFE/DFE enable, adaptation request/continuous/offcan controls, adaptation ACK/FOM, RX equalizer attenuation/VGA/CTLE/DFE values, IQ phase adjustment, reference/VCO load values, and RX valid override.
- PMA-side controls: lane MPLLA/MPLLB enable override, supervisor state, TX/RX reset/request overrides, TX beacon/async/clock/data enables, RX data enable, RTUNE request/ack, MPHY PWM clocks/data/term controls, and RX PMA IQ phase map override.
- TX/RX control timing: TX wait-for-MPLL-off time, RX-detect allowance by power state, TX clock selection, async beacon wait, RX LOS mask count, RX data-enable override counts, and continuous DCC/adaptation status.
- IRQ state: per-event status and clear bits for RX/TX reset/request/rate/pstate/adaptation events, lane mode, phase-2 calibration request/disable, lane loopback, and DCC on-demand events; aggregate mask registers control which events are masked.
- FSM and calibration state: override jump address/start/break bits, FSM monitor state and ALU/status flags, fast calibration bypass/shortcut flags, common calibration init/done bits, CR register/memory locks, TX DCC flags/status, and OCLA capture enables.

Visible always-on lane state domains include:

- Analog RX adaptation and calibration results: AFE/CTLE offsets, IQ/ATT/VGA/CTLE/DFE tap adaptation, DFE even/odd VDAC and reference offsets, RX phase adjustment, slicer control, RX adaptation done, and RX adaptation FOM.
- PLL and common calibration state: MPLLA/MPLLB coarse tune, MPLL disable bits, MPLL/RCAL init/done status, MPLL background state delay controls, and power-up done bits.
- Fast calibration flags: one-shot and continuous fast RX startup/adaptation/AFE/DFE/bypass/reference/IQ/VCO/DCC/VPHUD/VREF/sigdet flags plus TX common mode/RXDET/DCC flags.
- Signal-detect and PMA override state: LOS mask count, signal-detect filter controls, PMA SQ/VREF/termination/sigdet override values and enables, sigdet calibration enable/code fields, sigdet output override/input fields, RX VREFGEN enable, and TX/RX DCC bypass AC-cap override/input fields.
- Firmware/programming data registers: full-width `FW_MM_CONFIG`, `FW_CALIB_CONFIG`, `TX_DCC_CONFIG`, and `ADPT_CTL_0` through `ADPT_CTL_7` values.

Many fields follow the hardware override pattern of adjacent value and enable bits, such as `*_OVRD_VAL` plus `*_OVRD_EN`. The macros encode positions only; they do not define reset values, ordering requirements, or whether a field is read-only/write-only.

## Dependencies

Direct dependencies are limited to the C preprocessor and consumers that include this generated header. The constants are meaningful only with matching register address definitions from the same DCN 4.1.0 ASIC register set, likely neighboring `dcn_4_1_0_offset.h` or generated register headers in `drivers/gpu/drm/amd/include/asic_reg/dcn`.

Expected downstream consumers are AMDGPU DCN display/link/PHY code paths that program DPCSSYS/PHY registers through register access helpers. This chunk does not include those helpers, register base addresses, hardware reset values, or sequencing code.

The lane/block prefixes are part of the dependency contract. Applying `RAWLANE3` masks to rawlane2 addresses, or `RAWAONLANE1` masks to a lane0 register, may appear to work where duplicated bit layouts match, but that is not guaranteed by this chunk and can silently program the wrong hardware lane.

## Risks

- The range begins in the middle of `DPCSSYS_CR3_RAWLANE2_DIG_PMA_XF_MPHY_OVRD_IN`; earlier shifts and the register comment are outside this chunk. A merged report should reconcile that partial register with the previous chunk.
- The range ends immediately after `DPCSSYS_CR3_RAWAONLANE2_DIG_DFE_SUMMER_ODD_IDAC_OFST__DATA__SHIFT`; the remaining reserved shift and masks for that register continue after this chunk.
- This generated macro surface is untyped. Mask/shift mismatches, duplicate definitions, stale generated values, or address/mask lane mismatches are not caught by C type checking.
- Reserved fields are explicitly named and masked throughout the chunk. Driver code should preserve or avoid reserved bits unless hardware documentation requires otherwise, especially for analog PHY and calibration registers.
- Override value/enable pairs are easy to misuse. Setting only a value bit may have no effect, while enabling overrides during normal PHY sequencing can bypass hardware-controlled link training, calibration, or low-power transitions.
- Many fields control analog calibration, DCC, signal detection, VCO, PLL, RX adaptation, and power state timing. Incorrect values can cause intermittent link training, CDR lock, signal-detect, DFE/CTLE adaptation, or power transition failures that are hard to reproduce.
- Several register groups repeat across rawlane and always-on lanes. Mechanical generation reduces manual error, but also means a generator bug can propagate consistently across multiple lanes.

## Unresolved Cross-Chunk References

- Previous chunk: the complete `DPCSSYS_CR3_RAWLANE2_DIG_PMA_XF_MPHY_OVRD_IN` register group starts before line 137009.
- Next chunk: `DPCSSYS_CR3_RAWAONLANE2_DIG_DFE_SUMMER_ODD_IDAC_OFST` is only started in this chunk; its remaining fields continue after line 139456.
- Address macros, register offsets, reset defaults, and field access helper macros are outside this slice.
- Runtime users and programming sequences for PCS/PMA/FSM/IRQ/always-on analog fields are outside this chunk, so behavioral ordering, polling, interrupt handling, and calibration policies must be resolved from other driver files or hardware documentation.
