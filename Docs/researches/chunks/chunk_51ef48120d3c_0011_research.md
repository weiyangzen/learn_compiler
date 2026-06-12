# Chunk Research: chunk_51ef48120d3c_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 24379-26798

## Scope

This chunk is a generated AMD DPCS 3.1.4 shift/mask header segment. It contains only C preprocessor constants for hardware register bitfields: `#define` macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. There are no functions, structs, enums, storage definitions, branches, loops, or executable statements.

The range starts mid-register in `DPCSSYS_CR1_RAWLANE0_DIG_PMA_XF_RX_OVRD_OUT`, after that register's shift definitions and first two masks. It then continues through the remainder of RAWLANE0 PMA/TX/RX/PCS ATE groups, the full visible RAWLANE1 block, and most of the RAWLANE2 block through `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_ATE_RX_OVRD_IN_3`. The range ends before the final `RESERVED_15_8_MASK` for that RAWLANE2 register.

The chunk has 2,146 `#define` lines and 274 register-group comment delimiters. The visible register groups are mostly 16-bit field layouts, with many high bits named as `RESERVED_*`.

## APIs And Data Defined

The exported API surface is the macro namespace consumed by AMDGPU DPCS register helpers:

- `<REGISTER>__<FIELD>__SHIFT` gives a field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted bit mask in the hardware register.
- Register-group comments identify the packed register to which the following field constants belong.

Major visible families include:

- RAWLANE0 tail definitions for PMA receive override/status, lane retune request/ack, MPHY override, TX/RX control, PCS ATE RX/TX overrides, master MPLL loop control, VCO/ref load override, RX valid override, and TX-to-RX loopback override.
- RAWLANE1 complete groups from PCS TX/RX override and PCS input/output fields through lane numbering, reserved registers, ATE overrides, RX equalization, TX/RX termination control, RX phase-2 calibration, FSM control/status/fast-calibration flags, IRQ status/clear/mask registers, PMA override/status groups, TX/RX control, and PCS ATE groups.
- RAWLANE2 corresponding groups from PCS TX/RX through lane/FSM/IRQ/PMA/TX/RX/ATE fields, ending in `ATE_RX_OVRD_IN_3`.

The fields describe DPCS lane state and controls such as reset/request handshakes, power state (`PSTATE`), low-power disable (`LPD`), link width/rate, MPLL A/B select and enable, master MPLL override/loop state, TX async/beacon controls, RX/TX loopback enables, RX LOS and valid status, RX/TX data enable, PMA PWM/async/termination controls, RX equalization override values, calibration flags, FSM jump/break/lock/status bits, DCC status, IRQ status/clear/masks, and analog calibration load override fields.

## Control Flow

There is no software control flow inside this chunk. All control flow is indirect through consumers that include this header and use the macros to read, compose, update, or decode hardware register fields.

The implied consuming flow is:

1. Include `dpcs_3_1_4_offset.h` for register indices such as `ixDPCSSYS_CR1_RAWLANE*_DIG_*`.
2. Include this `dpcs_3_1_4_sh_mask.h` file for field positions and masks.
3. Use register helper macros, normally by token-pasting a register and field name, to combine an offset/index with the matching `__SHIFT` and `_MASK`.
4. Perform an indexed DPCS register read/write or read-modify-write through AMD display register access helpers.

Hardware sequencing is not encoded here, but the fields imply sequencing in consumers: reset/request/ack handshakes, enabling/disabling TX/RX data paths, changing rate/width/P-state/MPLL selections, polling calibration done/status flags, clearing IRQ bits, and masking or unmasking lane events.

## State And Data Effects

The macros themselves create no runtime state and have no direct side effects. They are compile-time constants.

When used by driver code, the fields represent or affect DPCS CR1 RAWLANE hardware state:

- PCS TX/RX control state: reset, request, acknowledgment, rate, width, low-power state, P-state, MPLL selection, async enable, beacon enable, detect-RX request/result, and loopback.
- PMA-facing state: TX/RX PMA request/ack, data enable, PWM clocks/data, async enable, termination control, lane retune request/ack, VCO/ref load override values, and RX IQ phase map.
- RX signal and adaptation state: LOS LFPS enable/threshold, RX valid, adapt request/continue/offcan continue, RX equalization, DFE/AFE adaptation, IQ phase offset, and phase-2 calibration request/ack.
- FSM and calibration state: FSM override/jump/break control, memory address/status monitor values, fast RX/TX calibration flags, common calibration status, DCC flags/status, CR lock bits, and OCLA observation enables.
- Interrupt state: per-lane IRQ status, clear, and mask fields for reset, request, rate, P-state, adaptation, lane mode, phase-2 calibration, loopback, DCC on-demand, and TX reset/request events.

Many registers contain paired value and enable fields, for example `*_OVRD_VAL` plus `*_OVRD_EN`. Consumers must usually set the value field and the corresponding enable bit together to make an override effective.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes both `dpcs/dpcs_3_1_4_offset.h` and this `dpcs/dpcs_3_1_4_sh_mask.h` header for DCN 3.1.4 resource setup.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`; it maps these register names to `ixDPCSSYS_CR1_RAWLANE*_*` register indices.
- Runtime access depends on AMD display register helper macros and tables that pair register offsets with shift/mask fields, such as `REG_GET`, `REG_UPDATE`, `REG_SET_FIELD`, `REG_GET_FIELD`, and related DC resource/link-encoder patterns.
- The authoritative valid values, reset values, read/write permissions, and sequencing rules are not in this generated mask header. They must come from the ASIC register database/specification and from the DCN 3.1.4 code paths that program DPCS.

## Risks And Invariants

- Generated-map fidelity is the main invariant. A wrong bit position or mask can compile cleanly while programming the wrong hardware bit.
- Shift/mask pairing is mandatory. Each field's `__SHIFT` must be used with the same register and field's `_MASK`; repeated lane blocks make copy/paste or token-paste mistakes easy to miss.
- The range is boundary-incomplete. It starts after some `DPCSSYS_CR1_RAWLANE0_DIG_PMA_XF_RX_OVRD_OUT` shifts and masks, and it ends before `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_ATE_RX_OVRD_IN_3__RESERVED_15_8_MASK`.
- RAWLANE0, RAWLANE1, and RAWLANE2 use highly similar layouts, but they are not interchangeable API names. Instance number errors can compile if another lane macro exists, yet target a different physical lane.
- Reserved masks are part of the generated layout and should not be treated as usable feature bits. Read-modify-write callers must preserve unrelated and reserved fields unless the hardware spec says otherwise.
- Several fields represent status, clear, lock, calibration, or IRQ mask semantics. This header does not indicate whether a field is read-only, write-one-to-clear, sticky, self-clearing, power-gated, or timing-sensitive.
- Narrow 16-bit masks are written as C integer constants with an `L` suffix. Consumers should avoid signedness or width assumptions when combining them in wider expressions.

## Unresolved Cross-Chunk References

- Previous lines are needed for the complete `DPCSSYS_CR1_RAWLANE0_DIG_PMA_XF_RX_OVRD_OUT` field definition, including its group comment and the missing shift definitions.
- The next chunk is needed for the final reserved mask of `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_ATE_RX_OVRD_IN_3` and the following RAWLANE2 groups.
- `dpcs_3_1_4_offset.h` is required to map each visible field group to the corresponding indexed register address.
- Driver consumers outside this chunk are required to determine actual access paths, lane-selection rules, polling/clear sequencing, and which fields are used for DCN 3.1.4 link training, calibration, and interrupt handling.
- The hardware register source database/specification is outside the repository chunk, so reset values, legal enumerations for multi-bit fields, and reserved-bit handling cannot be fully verified here.
