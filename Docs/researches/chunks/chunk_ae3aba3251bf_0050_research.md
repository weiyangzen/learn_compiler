# Chunk Research: chunk_ae3aba3251bf_0050

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 119911-122388

## Scope

This chunk is a generated AMD DCN 3.2.0 register shift/mask header segment. It contains only preprocessor constants and register-name comments for C20 PHY CR1 lane/raw always-on fields. There are no C functions, types, variables, branches, loops, or runtime statements in this range.

The requested range starts mid-register: line 119911 contains the mask half of `C20_PHY_CR1_RAWLANEX_DIG_TX_IRQ_CTL_LANE_XCVR_MODE_IRQ`, while that register's comment and shift definitions are in the previous chunk. It then covers CR1 `RAWLANEX` TX/RX control, PCS/FW/PMA transfer, IRQ, FSM, and many `RAWLANEAONX` TX/RX calibration and adaptation registers. It ends mid-register at `C20_PHY_CR1_RAWLANEAONX_DIG_RX_ADPT_CTL_1`, showing only `VAL__SHIFT` and omitting the corresponding mask in the next chunk.

Within the range there are 2,085 `#define` lines and 393 visible `//REGISTER` comments.

## APIs And Data Defined

The exported API is a macro namespace for register bitfield packing:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted field mask.

Major register groups visible in this chunk are:

- `C20_PHY_CR1_RAWLANEX_DIG_TX_*`: TX interrupt clear/status, TX FSM control, clock selection, OFFCAN continuous status, rate IRQ acknowledge, TX termination code, firmware power-up done, MPLLA/MPLLB restore calibration enables, PMA lane/supervisor override inputs and outputs, TX request/reset overrides, and lane RTUNE request/ack handshakes.
- `C20_PHY_CR1_RAWLANEX_DIG_RX_PCS_XF_*`: RX PCS transfer override/input/output registers for reset, request, p-state, low-power detect, data enable, inversion, CDR SSC, adaptation request/progress, margin IQ/VDAC, recalibration force/skip/bank selection, loopback, context selection, ACK, and context configuration. The context config registers expose equalization, AFE, DFE, CDR, rate, width, signal-detect, termination, DCC bypass, continuous adaptation, OFFCAN, and unique-id fields.
- `C20_PHY_CR1_RAWLANEX_DIG_RX_FW_XF_*`: RX firmware transfer override/input/output fields for reset/request, p-state, LPD, rate, width, DFE bypass, adaptation request, delta IQ, ACK/RX valid override, adaptation ACK/FOM, TX pre/main/post direction, RX clock enables and reset controls.
- `C20_PHY_CR1_RAWLANEX_DIG_RX_IRQ_CTL_*`: RX IRQ mask and enable flags plus per-event status/clear fields for reset, request, rate, p-state, adapt request/disconnect, termination, and margining lifecycle events such as IQ start, VDAC start, error clear, init, finish, and global margin IRQ.
- `C20_PHY_CR1_RAWLANEX_DIG_RX_CTL_*`: RX term code, OFFCAN/adaptation status, adaptation mode/select, PPM drift, CDR detect, PMA misc controls, adaptation mode overrides/enables, FOM status, reference error, IQ left/right, phase adjust linear/map values and update bits, margin delta/status/error, RX FSM IRQ enables, rate IRQ ack, IQ code read/write fields, and PMA transfer request/reset/ack overrides.
- `C20_PHY_CR1_RAWLANEX_DIG_FSM_*`: raw lane FSM override command controls, jump bank, mask auto-reset, breakpoints, memory address/status monitors, firmware config stage, 12 full-width firmware scratch registers, CR register/memory locks, fast-mode flags, many one-bit skip controls for TX/RX startup/rate/continuous calibrations and adaptations, and RX calibration status.
- `C20_PHY_CR1_RAWLANEAONX_DIG_TX_*`: TX firmware state bits, memory breakpoint/SRAM recovery controls, CCA loop/wait counters, startup/continuous algorithm controls, fast flags, high-power protection and lane transceiver-mode overrides/inputs, initial power-up done, TX overrides, MPLLA/MPLLB DCC banked CM/diff values for four banks, per-bank and aggregate TX calibration-done status, current DCC code readouts, calibration bank selection, and TX disable input.
- `C20_PHY_CR1_RAWLANEAONX_DIG_RX_*`: RX startup calibration and startup adaptation algorithm skip controls, continuous algorithm controls, fast flags, VGEN/sigdet/AFE/reference/DFE/setup offset fields, VDAC range, AFE CTLE bank offsets, IQ calibration controls and limits, banked RX DCC full/half data/bypass/phase values for banks 0-3, RX calibration done and bank selection, current DCC code readouts, IQ control, adaptation error slicer mode, banked adaptation results for ATT/VGA/CTLE/DFE taps, DFE tap1 offset subfields, IQ/adapt reference-error/done results, and RX-to-TX equalization direction/threshold controls.

Most registers are 16-bit PHY control/status containers. Common layouts are one-bit flags at bit 0 with high `RESERVED_*` masks, paired value/override-enable fields, banked calibration values split into low/high bytes, and full-register `VAL` fields using mask `0xFFFFL`.

## Control Flow

There is no software control flow in this chunk. The ordering is generated register order: a `//REGISTER` marker followed by all shift macros, then all mask macros for that register.

The implied hardware programming flow lives outside this file:

1. Driver code selects the matching CR1 register address from the generated offset/address header.
2. Register helper macros combine offsets with these shift/mask constants.
3. Display PHY sequences use the constants to program, poll, acknowledge, or preserve fields during TX/RX power-up, calibration, adaptation, and interrupt handling.

The names imply external sequencing rules, but this chunk does not encode them. For example, override values generally pair with override-enable bits, IRQ status fields pair with separate `_CLR` fields, calibration fields pair with done/status bits, and banked calibration values pair with bank select fields. The legal ordering, delays, and polling loops must be recovered from the driver logic or hardware specification.

## State And Side Effects

The macros themselves define no runtime state and have no side effects beyond preprocessor symbol creation.

When consumed by register access code, these fields describe mutable CR1 lane hardware state:

- TX state includes lane mode IRQ status/clear, TX FSM IRQ enables, TX clock selection, firmware power-up done, TX termination/RTUNE state, MPLLA/MPLLB restore-calibration enables, PMA TX request/reset handshakes, lane MPLL enable overrides, and TX DCC/calibration banks.
- RX PCS and firmware transfer state includes reset/request/ACK handshakes, p-state, rate/width, low-power detect, data enable, polarity inversion, CDR SSC, adaptation request/progress, margining, recalibration controls, loopback, context selection, RX valid, adaptation FOM, and TX pre/main/post direction feedback.
- RX IRQ state includes mask bits, enable bits, raw event bits, and clear bits for lane-control, adaptation, termination, and margining events.
- RX control state includes termination code, adaptation and OFFCAN continuous status, adaptation mode/select, CDR detection, PMA misc control, phase/IQ calibration code read/write windows, and margin status/error fields.
- FSM state includes override commands, jump bank, breakpoints, firmware scratch storage, lock bits, fast-mode bits, skip-calibration bits, and observable firmware/FSM status.
- Always-on TX/RX calibration state includes algorithm skip/fast flags, banked DCC and IQ calibration results, VDAC/IDAC offsets, signal-detect and AFE trims, adaptation banks, DFE tap offsets, reference-error readouts, calibration done bits, bank selection, and TX equalization feedback thresholds.

Field names ending in `_STATUS`, `_DONE`, `_ACK`, `_FOM`, `_ERR`, `_RD`, `_IN`, or `_OUT` may be read-only status mirrors or hardware-owned handshakes. Field names ending in `_CLR` are likely clear/acknowledge paths. This header does not state access permissions, reset values, write-one-to-clear behavior, sticky behavior, polling requirements, or legal enum encodings.

## Dependencies

This `_sh_mask` header depends on companion generated register offset/address definitions to locate the fields in hardware, especially:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`

Runtime users also depend on AMDGPU/DC register helper macros and code paths that combine offsets, masks, and shifts for read-modify-write operations.

The semantic source of truth is the DCN 3.2.0/C20 PHY register database or hardware specification. This chunk only exposes field positions and masks; it does not define ownership, access type, reset values, enumerations, timing, or safe programming sequences.

Neighboring chunks are required to reconstruct the two partial registers at the line-range boundaries.

## Risks And Invariants

- The chunk begins in the middle of `C20_PHY_CR1_RAWLANEX_DIG_TX_IRQ_CTL_LANE_XCVR_MODE_IRQ`; only the two mask macros are visible here. Any register inventory generated from local `//` comments alone would miss this register.
- The chunk ends in the middle of `C20_PHY_CR1_RAWLANEAONX_DIG_RX_ADPT_CTL_1`; the visible `VAL__SHIFT` has no matching mask in this range.
- These definitions are precision-sensitive generated hardware data. A wrong field name, bank number, shift, mask, or `CR1`/`RAWLANEX`/`RAWLANEAONX` prefix can compile cleanly while programming the wrong hardware bit.
- The register families are intentionally repetitive across TX/RX, PCS/FW/PMA transfer views, MPLLA/MPLLB, banks 0-3, startup/continuous algorithm controls, DCC full/half/data/bypass/phase values, and adaptation banks. Repetition should not be collapsed unless instance identity is preserved.
- `RESERVED_*` masks are present throughout. Consumers should preserve reserved bits during read-modify-write unless the hardware spec explicitly allows writing them.
- Override patterns generally use a value bit/field plus a separate override-enable bit. Setting an override value without the enable bit may do nothing; leaving an enable bit set can force PHY behavior after the intended diagnostic or calibration window.
- IRQ/event patterns use separate mask, enable, status, and clear registers. Treating a status bit as an enable bit, or a clear bit as a level value, can lose events or leave interrupts stuck.
- Banked calibration/adaptation fields require coherent bank selection. Reading or writing banked DCC/IQ/DFE/ATT/VGA/CTLE values against the wrong bank can silently use stale calibration data.
- FSM override, jump, breakpoint, scratch, and lock fields are powerful debug/firmware controls. Misuse can interfere with PHY firmware execution or hide register/memory access.
- Status-looking fields such as `*_DONE`, `*_ACK`, `*_STATUS`, `*_FOM`, `*_ERR`, `*_IN`, and `*_OUT` should not be assumed writable just because masks are defined.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the start of `C20_PHY_CR1_RAWLANEX_DIG_TX_IRQ_CTL_LANE_XCVR_MODE_IRQ`, including its register comment and shift definitions.
- The next chunk is needed for the rest of `C20_PHY_CR1_RAWLANEAONX_DIG_RX_ADPT_CTL_1`, including at least the corresponding `VAL_MASK`, and for subsequent RAWLANEAONX RX adaptation-control registers.
- The companion `dcn_3_2_0_offset.h` file is needed to map these field macros to concrete register addresses.
- Driver source outside this generated header is needed to identify which fields are actively used on DCN 3.2.0, which are read-only status, and which require delays, polling, IRQ acknowledgement, or write-one-to-clear handling.
- Hardware documentation or the original register database is required to verify reset values, legal enum values, field signedness, bank-selection semantics, sticky/clear behavior, and safe ordering for CR1 TX/RX calibration, DCC, adaptation, margining, and FSM override flows.
