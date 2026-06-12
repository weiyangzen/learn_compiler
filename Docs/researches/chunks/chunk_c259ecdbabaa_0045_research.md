# Chunk Research: chunk_c259ecdbabaa_0045

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 107543-110214

## Scope

This chunk is a generated AMD DPCS 4.2.3 register bitfield shift header slice. It contains only C preprocessor `#define` constants and register-heading comments; there are no functions, structs, enums, executable statements, or runtime data objects.

The range starts in the middle of `C20_PHY_CR0_RAWLANE1_DIG_TX_FW_XF_OVRD_IN_1`, because the heading and first fields for that register are immediately before line 107543. It then covers the end of RAWLANE1 TX firmware interface fields, the rest of RAWLANE1 TX/RX PCS/FW/IRQ/CTL/PMA/FSM shift fields, a complete repeated RAWLANE2 digital lane block, and most of the repeated RAWLANE3 digital lane block. It ends inside `C20_PHY_CR0_RAWLANE3_DIG_FSM_SKIP_RX_BYPASS_STARTUP_CAL`; the reserved-field shift for that register and later RAWLANEAON definitions continue after the requested range.

## APIs And Data Defined

The exported API surface is the generated macro naming convention:

- `C20_PHY_CR0_RAWLANE<n>_<REGISTER>__<FIELD>__SHIFT` gives a bit offset within a hardware register field.
- Comment headings such as `//C20_PHY_CR0_RAWLANE2_DIG_RX_IRQ_CTL_IRQ_MASK` group related field macros but do not create C symbols.
- This requested range contains shift macros only. Matching `_MASK` macros for these registers are expected elsewhere in the same generated header, outside this line range.

Major visible register families include:

- TX PCS/FW interface fields for lane-level override inputs, normal inputs, outputs, context configuration, request/ack handshakes, lane numbering, power state, rate, width, MPLL selection, DCC controls, term controls, loopback, deskew, TX cursor/unique-id fields, and firmware power-up completion.
- TX interrupt and control fields for rate, request, reset, RX-to-TX parallel loopback, RTUNE, TX termination, lane transceiver mode, interrupt masks, interrupt enables, interrupt status, clear bits, FSM control, clock selection, rate IRQ acknowledge, and MPLLA/MPLLB restart-calibration enables.
- TX PMA transfer fields for lane and supervisor MPLL state, lane override inputs/outputs, PMA request/reset overrides, ACK, and RTUNE request/ack flow.
- RX PCS/FW interface fields for reset/request/ack handshakes, power state, low-power disable, data enable, inversion, CDR SSC enable, adaptation request, CDR tracking, lane width/rate, MPLL selection, CTLE boost, DFE tap enable, termination control, CDR frequency and tolerance, RX equalization fields, context configuration, and firmware adaptation feedback.
- RX interrupt and control fields for reset, request, rate, pstate, adaptation request/disable, termination, RX margin events, margin clear/init/finish/global events, masks, enables, status, clear registers, adaptation mode/selection/FOM, reference-error and IQ readback, phase-adjust linear/map controls, margin deltas/status/errors, FSM control, and IQ/phase-update helper registers.
- RX PMA transfer fields for PMA request/reset override outputs, ACK input, and RX ACK override input.
- Per-lane firmware state-machine fields for FSM override/jump controls, jump bank, breakpoint controls, memory-address monitor, status monitor, firmware configuration stage, scratch/debug registers, CR lock bits, fast-path controls, skip-calibration controls, and RX calibration status.

RAWLANE2 and RAWLANE3 largely repeat the same register names and field layouts seen for RAWLANE1. RAWLANE1 is incomplete at the beginning of the chunk because earlier TX PCS and the start of TX FW override fields are in the previous chunk.

## Control Flow

There is no runtime control flow in this chunk. The defines affect behavior only through compile-time macro expansion in driver code that includes this header.

The usual consuming flow is:

1. A DPCS 4.2.3 consumer includes the offset header for register addresses and this shift/mask header for bitfield positions.
2. AMD register helper macros or token-pasting helpers combine register names, field names, offsets, masks, and shifts.
3. MMIO read/modify/write helpers use `__SHIFT` and `_MASK` constants to extract or insert field values.
4. Hardware behavior changes only when external driver code writes the corresponding register fields.

The visible field groups participate in PHY lane bring-up, power sequencing, link-rate transitions, interrupt handling, TX/RX request-ack protocols, RX adaptation, margining, calibration skip/fast modes, debug override, and firmware FSM diagnostics.

## State And Data Effects

This chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware register layout.

State affected by consumers includes:

- TX lane state: reset, request, acknowledge, P-state, low-power disable, rate, width, MPLL/MPLLA/MPLLB state, TX clock enable, deskew controls, DCC settings, term code, cursor settings, loopback, RX-detect result, and TX lane transceiver mode.
- RX lane state: reset, request, acknowledge, valid/data-enable status, inversion, P-state, rate, width, CDR SSC/tracking, adaptation request/disable, CTLE/DFE/equalization controls, termination controls, margining state, phase-adjust controls, and RX PMA handshakes.
- Interrupt state: TX and RX IRQ mask/enable/status/clear bits, including rate, request, reset, loopback, RTUNE, termination, lane mode, adaptation, pstate, and margining events.
- Firmware FSM state: override jump command fields, command-ready/status monitor bits, ALU/wait/mask monitor bits, firmware configuration completion flags, scratch/debug values, CR register/memory locks, and fast/skip calibration controls.
- Debug and override state: many registers pair an override value field with a corresponding `*_OVRD_EN` bit. Consumers must coordinate value and enable fields to avoid forcing stale hardware states.

Reserved fields are exposed as shift macros throughout the chunk. Their presence documents bit positions but should not be treated as permission to write reserved bits.

## Dependencies

- The matching offset header for DPCS 4.2.3 register addresses is outside this chunk, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`.
- Matching `_MASK` macros for the same registers are outside the requested line range in this same `dpcs_4_2_3_sh_mask.h` header.
- Consumers depend on AMDGPU/DC register-access helpers that apply offset, shift, and mask constants to MMIO reads and writes.
- Semantic meaning for multibit values such as `PSTATE`, `RATE`, `WIDTH`, cursor fields, DCC controls, CTLE/DFE fields, CDR frequency/tolerance, margin controls, FSM jump addresses, and skip/fast calibration bits depends on hardware documentation or the generated register database, not on this chunk alone.
- The RAWLANE1/2/3 repeated layout depends on adjacent chunks for RAWLANE0, the start of RAWLANE1, the end of RAWLANE3, and subsequent AON-lane registers.

## Risks And Invariants

- Macro spelling is ABI-like within the generated driver headers. Token-pasting register helpers require exact `C20_PHY_CR0_RAWLANE...`, field, and `__SHIFT` names.
- Shift values must remain coherent with the corresponding masks outside this range. A wrong shift can silently corrupt neighboring bitfields while compiling cleanly.
- The chunk boundaries split two register groups: the first visible lines belong to a heading before line 107543, and the final visible line starts a register whose reserved shift continues after line 110214.
- RAWLANE1/2/3 definitions are highly repetitive. Generation or manual edit errors can accidentally duplicate the wrong lane prefix or carry a field layout to the wrong lane.
- Hardware-control fields cover reset, clock, power, calibration, CDR, equalization, IRQ, and firmware FSM behavior. Incorrect values may break link training, lane power sequencing, RX lock, PHY calibration, diagnostic flows, or debug override recovery.
- Override registers commonly require setting both a value and an enable bit. Enabling an override with stale values, or setting override values without enable bits, can produce confusing or partial behavior.
- Reserved field macros should be preserved and not repurposed by consumers unless an authoritative hardware contract says otherwise.

## Unresolved Cross-Chunk References

- Lines before 107543 contain the heading and earlier fields for `C20_PHY_CR0_RAWLANE1_DIG_TX_FW_XF_OVRD_IN_1`, plus earlier RAWLANE1 TX PCS definitions.
- Lines after 110214 contain the rest of `C20_PHY_CR0_RAWLANE3_DIG_FSM_SKIP_RX_BYPASS_STARTUP_CAL`, additional RAWLANE3 FSM skip-calibration fields, RAWLANE3 RX calibration status, and RAWLANEAON register fields.
- The matching mask constants and register address offsets are outside the requested range.
- The C files and register-helper macros that actually read/write these fields are outside this header chunk.
- Legal values and sequencing requirements for the hardware fields are not visible in this generated shift-only slice.
