# Chunk Research: chunk_b8231a9cf451_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 92944-95326

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header. It contains C preprocessor constants for CR4 raw-lane digital PCS/PMA/FSM/IRQ/TX/RX fields. The range starts inside `DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_PCS_IN`, covers the tail of raw lane 1, covers a full raw lane 2 register-field sequence, and ends inside `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN`.

The chunk is data-only. It defines no functions, structs, enums, inline helpers, or executable code. The visible API is 2,111 `#define` lines: 1,057 `*_SHIFT` constants and 1,054 field-mask constants, plus generated register-group comment markers.

## APIs And Data Defined

- Public macro names follow `DPCSSYS_CR4_RAWLANE<n>_<block>__<field>__SHIFT` and `DPCSSYS_CR4_RAWLANE<n>_<block>__<field>_MASK`.
- Numeric `*_SHIFT` values are bit positions within 16-bit-style register fields, commonly `0x0` through `0xf`.
- Numeric `*_MASK` values are hexadecimal masks, usually with an `L` suffix and commonly bounded to `0x0000FFFFL`.
- The visible lane coverage is 1,025 lines for `RAWLANE1`, 1,085 lines for `RAWLANE2`, and 273 lines for the opening portion of `RAWLANE3`.
- `RAWLANE1` in this range begins with the remaining `TX_PCS_IN` fields: `MPLL_EN`, `MSTR_MPLLA_STATE`, `MSTR_MPLLB_STATE`, `DETRX_REQ`, and `RESERVED_15_15`, followed by the corresponding full `TX_PCS_IN` masks.
- `RAWLANE1` and `RAWLANE2` cover repeated PCS transfer groups: TX override/input/output, RX override/input/output, RX PCS input/output, adaptation status/FOM, RX-directed TX pre/main/post controls, lane number, reserved registers, ATE override, EQ overrides, TX/RX termination controls, and RX phase-2 calibration.
- `RAWLANE1` and `RAWLANE2` also cover digital FSM monitor/control fields, fast calibration/adaptation state flags, common-calibration status, CR lock, TX DCC state, OCLA capture selectors, TX EQ update flag, and RX IQ phase offset.
- `RAWLANE1` and `RAWLANE2` include IRQ status, IRQ clear, and IRQ mask field definitions for reset, request, rate, pstate, adaptation request/disable, RX phase-2 calibration, lane loopback, DCC on-demand, TX reset, and TX request events.
- `RAWLANE1` and `RAWLANE2` include PMA interface field definitions for lane/supervisor overrides, PMA TX/RX input and output buses, lane retune control, MPHY overrides, and RX adaptation override output.
- `RAWLANE1` and `RAWLANE2` include local TX/RX control status groups such as `TX_FSM_CTL`, `TX_CLK_CTL`, `TX_DCC_CONT_STATUS`, `RX_FSM_CTL`, `RX_LOS_MASK_CTL`, `RX_DATA_EN_OVRD_CTL`, `OFFCAN_CONT_STATUS`, `ADAPT_CONT_STATUS`, and UPCS/OCLA control.
- `RAWLANE3` in this chunk contains the beginning of the same repeated pattern from `PCS_XF_TX_OVRD_IN` through the first ten shift constants of `PCS_XF_ATE_OVRD_IN`.

## Control Flow

There is no runtime control flow in this chunk. The constants become compile-time inputs to register access code that includes `dpcs_4_2_0_sh_mask.h`.

Typical consuming flow is:

1. `dcn31_resource.c` includes `dpcs/dpcs_4_2_0_offset.h` and this matching shift/mask header.
2. Register definitions use `ixDPCSSYS_CR4_RAWLANE*...` offsets from the offset header and `DPCSSYS_CR4_RAWLANE*...__FIELD_MASK` / `__FIELD__SHIFT` macros from this header.
3. AMD display register helpers read, mask, shift, update, and write DPCS fields through indirect DPCS register addresses.

The field names imply hardware handshakes rather than software branches: request/ack pairs, override enable/value pairs, IRQ status/clear/mask pairs, calibration/adaptation state flags, and TX/RX data enable controls.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to mutate or observe CR4 DPCS raw-lane hardware state.
- TX state represented here includes reset/request, pstate, low-power disable, width, rate, MPLL selection/enable/state, beacon enable, DETRX request/result, voltage/current boost overrides, data enable, common-mode, RX detection, DCC, TX EQ update, and TX clock control.
- RX state represented here includes reset/request, rate, width, pstate, low-power disable, CDR/VCO load and low-frequency state, AFE/DFE adaptation enable/request/continuous controls, loss-of-signal thresholds, data enable, RX adaptation FOM/ack, phase-2 calibration, EQ gains/taps, and IQ phase offset.
- PMA/FSM/IRQ state represented here includes lane/supervisor override state, MPHY override status, RX adaptation override output, fast-startup/calibration state-machine flags, common calibration status, IRQ mask/clear/status bits, and OCLA debug capture fields.
- Several fields use paired value/enable conventions, for example `*_OVRD_VAL` with `*_OVRD_EN` or `*_ATE_OVRD_VAL` with `*_ATE_OVRD_EN`; consumers must set both fields consistently for an override to take effect.

## Dependencies

- This file depends on its include guard and generated naming convention from the surrounding header. The chunk is not standalone.
- The matching offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; visible related offsets include `ixDPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_PCS_IN 0x3102`, `ixDPCSSYS_CR4_RAWLANE2_DIG_IRQ_CTL_IRQ_MASK 0x324d`, and `ixDPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN 0x3318`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this header for DCN 3.1 / Yellow Carp resource setup.
- Register access depends on AMD display register-helper code, indirect DPCS address/data programming, and generated token-pasting macros that expect the exact field names and suffixes.
- Neighbor DPCS headers such as `dpcs_4_2_2_offset.h` and other `dpcs_*_sh_mask.h` variants show the same repeated lane/register shape for related ASIC revisions, but this file remains the DPCS 4.2.0 contract.

## Risks And Invariants

- The main invariant is exact hardware-register-map fidelity. A changed shift or mask can silently program the wrong hardware bit while still compiling.
- `*_SHIFT` and `*_MASK` pairs must stay aligned. For example, a multi-bit field such as `RATE`, `WIDTH`, `PSTATE`, `VCO_LD_VAL`, or `IBOOST_LVL` depends on both the low-bit shift and the mask width.
- The repeated lane blocks must preserve lane numbers. Copying a `RAWLANE1` macro name or mask into the `RAWLANE2` or `RAWLANE3` area would create either duplicate macro definitions or register programming against the wrong lane.
- Reserved fields are still part of the generated API. Consumers may use reserved masks for whole-register preservation, so removing or renaming them can break token-pasted code or generated validation.
- IRQ groups use status/clear/mask naming patterns. Mixing `*_IRQ`, `*_IRQ_CLR`, and `IRQ_MASK` fields can cause missed interrupts, uncleared latched events, or unintentionally masked lane events.
- Override value/enable fields are high-risk because setting only the value or only the enable bit can leave hardware controlled by a stale override value.
- The chunk boundaries split register groups: the first visible lines are the middle of `RAWLANE1_DIG_PCS_XF_TX_PCS_IN`, and the final visible lines stop before the masks and remaining fields for `RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN`.

## Unresolved Cross-Chunk References

- Lines before 92944 contain the start of `DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_PCS_IN`, including earlier shifts for `RESET`, `REQ`, `PSTATE`, `LPD`, `WIDTH`, `RATE`, and `MPLLB_SEL`.
- Lines after 95326 contain the rest of `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN`, including later shifts and all masks, followed by the rest of raw lane 3 and later file content.
- Absolute register addresses require the matching offset header and the indirect DPCS addressing path; this chunk only supplies bitfield positions and masks.
- The generated source database for DPCS 4.2.0 is not visible here, so semantic meanings beyond field names, reserved bits, and repeated register structure must be verified against external hardware documentation or neighboring implementation code.
