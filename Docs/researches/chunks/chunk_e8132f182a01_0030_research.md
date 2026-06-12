# Chunk Research: chunk_e8132f182a01_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 71132-73570

## Scope

This chunk is a generated AMD DCN 3.2.0 shift/mask header slice for `C20_PHY_CR0` raw lane digital PHY registers. It contains only preprocessor constants and register-heading comments. There are no C functions, structs, enums, executable statements, or local declarations.

The macros follow the generated register-field API pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The values are 16-bit-oriented bit positions and bit masks, usually with `RESERVED_*` fields completing the register layout. The slice starts after the first part of `C20_PHY_CR0_RAWLANE0_DIG_TX_PCS_XF_OVRD_IN_2` and ends before the full definition of `C20_PHY_CR0_RAWLANE1_DIG_RX_IRQ_CTL_IRQ_EN_FLAGS`, so both boundary registers are cross-chunk.

## APIs And Data Defined

The chunk defines macro APIs for roughly 315 register blocks across rawlane0 and the beginning of rawlane1. Major groups are:

- Rawlane0 TX PCS/FW transfer controls: PCS override input/output, actual input/output, context configuration, firmware transfer override/input/output, lane number, request/reset/ack handshakes, pstate, low-power, data enable, inversion, beacon, MPLL, master PLL state, deskew, recalibration, rate, width, termination, boost, DCC, unique ID, and context select fields.
- Rawlane0 TX interrupt/control/PMA fields: TX IRQ masks/enables/status/clear bits for rate, reset, request, RX-to-TX parallel loopback enable/disable, RTUNE, termination control, and lane transceiver mode; TX FSM control, clock selection, off-channel continuous status, rate IRQ acknowledge, termination code, firmware power-up done, MPLLA/MPLLB restart calibration, PMA lane/supervisor overrides, PMA request/reset acknowledgements, and RTUNE request/ack fields.
- Rawlane0 RX PCS/FW transfer controls: RX PCS override/input/output, context configuration, firmware transfer override/input/output, adaptation acknowledge/FOM, TX pre/main/post direction feedback, RX clock enables, pstate, low-power, data enable, inversion, CDR SSC, adaptation, margining, signal detect, detect RX request/result, rate, width, DFE bypass, CDR VCO settings, divider/reference/VCO load values, SIGDET thresholds, termination, DCC bypass, voltage-regulator bypass, continuous adaptation/off-channel flags, and unique ID.
- Rawlane0 RX IRQ/control/PMA fields: RX IRQ masks/enables/status bits for reset, request, rate, pstate, adapt request/disable, termination control, margin global/start/error/init/finish events, plus matching clear registers. Control fields include termination code, off-channel/adapt-continuous status, adaptation mode/selection/enables, PPM drift, CDR detect status, PMA miscellaneous controls, adaptation FOM/error/IQ direction/status, phase-adjust linear/map/update fields, margin deltas/status/error, RX FSM control, rate IRQ acknowledge, IQ read/write code fields, phase-adjust update enable, and RX PMA override/input fields.
- Rawlane0 firmware/FSM debug and calibration gating fields: FSM override/jump/control, breakpoints, memory address/status monitors, firmware config stage, scratch registers 0-11, CR lock, fast supervisor/TX/RX modes, and many single-bit fast/skip controls for TX DCC calibration and RX startup/continuous calibration, adaptation, VCO wait/cal, DFE/IQ/DCC/SIGDET/VGEN/VGA/CTLE/ATT/margining stages, ending with RX calibration status.
- Rawlane1 TX blocks: the same generated TX PCS/FW/IRQ/control/PMA family as rawlane0, starting at rawlane1 TX PCS lane override/input and continuing through PMA RTUNE controls.
- Rawlane1 RX prefix: RX PCS/FW transfer controls, RX context configuration, RX firmware adaptation/direction/clock/output fields, and the start of RX IRQ mask and IRQ enable flag definitions.

These definitions are a compile-time API for register programming code that combines a register offset from the companion offset header with a field `__SHIFT` and `_MASK` from this header.

## Control Flow

There is no software control flow in this chunk. Runtime flow is implied by the hardware protocols described by the field names:

- Request/reset/ack pairs (`REQ`, `RESET`, `ACK`) model handshakes between PCS, firmware, PMA, and lane control logic.
- Override fields consistently pair a value bit or bitfield with an `*_OVRD_EN` enable bit, implying caller-managed selection between hardware/FW-driven values and forced values.
- Interrupt registers split into mask, enable, status, and clear fields. Driver code must sequence these outside this header by masking/enabling events, observing status, acknowledging where required, and writing clear bits.
- TX/RX FSM and calibration skip/fast fields influence hardware state-machine paths. This header names the bits but does not define ordering, delays, polling loops, or legal state transitions.
- Context configuration fields (`CNTX_CFG_*`, `CNTX_SEL`) imply per-context lane setup selected by separate control fields.

## State And Data Effects

The macros mutate no C state by themselves. When used by register helpers, they address hardware state in the C20 PHY raw lanes:

- TX lane state includes link number, loopback controls, pstate, low-power, data enable, polarity inversion, beacon, MPLL selection/enable/state, deskew, recalibration, rate, width, DCC, termination, boost, driver enable, off-channel continuation, and unique lane identity.
- TX PMA/supervisor state includes MPLLA/MPLLB enables and states, TX request/reset override outputs, lane RTUNE request/ack, and restart calibration enables.
- RX lane state includes pstate, low-power, data enable, inversion, CDR SSC, adaptation request/progress, margining controls, signal detect, DFE bypass, CDR/VCO/reference settings, termination, DCC, voltage-regulator bypass, continuous adaptation/off-channel operation, and unique ID.
- RX control state includes adaptation mode and selection, FOM/error/IQ readings, phase adjustment, margin delta/status/error, IQ code read/write paths, and PMA miscellaneous controls including adaptation/fom override, switch, DAC calibration enable, and RX-valid override.
- IRQ state includes mask/enable/status/clear fields for lane-rate changes, resets, requests, loopback transitions, RTUNE, term control, pstate/adaptation, and margining.
- FSM/debug state includes direct FSM override/jump controls, breakpoints, monitor registers, scratch registers, CR lock bits, and many single-bit controls that can force fast paths or skip calibration stages.

Because these are field constants only, all validation, serialization, read-modify-write behavior, polling, and error handling must be supplied by consumers.

## Dependencies

- File-level include guards and any file comments are outside this line range.
- Register address and instance definitions are not present here; the matching offsets are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`.
- Consumers depend on exact generated spelling. AMD display code commonly builds register tables by matching register names and field names between offset headers, shift/mask headers, and field-table macros.
- Numeric correctness depends on the upstream register generator or hardware specification. This chunk provides no explanatory comments beyond register headings and field names.
- The rawlane1 definitions mirror rawlane0 naming with only the lane index changed for many groups; users must pair them with matching rawlane1 offsets rather than rawlane0 offsets.

## Risks And Invariants

- The chunk is not syntactically self-contained as a logical register section. It starts in the middle of `C20_PHY_CR0_RAWLANE0_DIG_TX_PCS_XF_OVRD_IN_2` masks and ends in the middle of `C20_PHY_CR0_RAWLANE1_DIG_RX_IRQ_CTL_IRQ_EN_FLAGS`.
- A mismatch between a `__SHIFT` and `_MASK` macro can silently pack or decode the wrong hardware bits. This is especially risky because most fields are dense 16-bit fields and many registers differ only by lane number, TX/RX direction, or `_OVRD_EN` suffix.
- Reserved masks are part of the generated layout and should not be treated as writable feature fields. Callers should preserve reserved bits unless the hardware programming guide explicitly says otherwise.
- Override value bits without the corresponding override enable bit generally should have no intended forcing effect. Conversely, enabling an override with stale value bits can force lane reset/request/power/adaptation/margining state unexpectedly.
- IRQ status and clear fields have similar names but opposite use. Accidentally writing status definitions as clear definitions, or mixing mask and enable fields, can lose or block events.
- FSM jump/override, CR lock, calibration skip, fast-mode, and PMA reset/request controls can disrupt low-level PHY training and link bring-up. These fields require sequencing knowledge not present in this header.
- Many field widths are small and encoded: pstate is commonly 2 bits; rate and width are commonly 3 bits; context and unique IDs vary; calibration/status fields may be single-bit. The macros only mask values and do not enforce semantic ranges or legal combinations.

## Unresolved Cross-Chunk References

- The beginning of `C20_PHY_CR0_RAWLANE0_DIG_TX_PCS_XF_OVRD_IN_2` is before line 71132; this chunk only includes its trailing mask definitions.
- The remainder of `C20_PHY_CR0_RAWLANE1_DIG_RX_IRQ_CTL_IRQ_EN_FLAGS`, including later masks and following rawlane1 RX IRQ/control registers, is after line 73570.
- Rawlane0 TX PCS lane override/input definitions before `TX_PCS_XF_OVRD_IN_3` are in an earlier chunk.
- Rawlane1 RX control, PMA, FSM, and any later lane instances are outside this chunk.
- The companion offset header and higher-level DCN 3.2 display/PHY code determine which of these fields are actually referenced, how lane instances are selected, and how register writes are sequenced.
- Hardware documentation or generator metadata is needed to verify whether similarly named rawlane0 and rawlane1 fields are intentionally identical and whether any fields are read-only, write-one-to-clear, sticky, or reserved for firmware use.
