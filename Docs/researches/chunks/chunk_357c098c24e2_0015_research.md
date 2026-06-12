# Chunk Research: chunk_357c098c24e2_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 33381-35769

## Scope

This chunk is a generated-style AMD DPCS 4.2.0 register shift/mask header segment. It contains only C preprocessor `#define` constants for bit shifts and masks; it defines no functions, structs, enums, storage, or executable control flow.

The range starts mid-register with the final visible mask for `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP`, continues through many RAWLANE0, RAWLANE1, and RAWLANE2 register-field definitions, and ends mid-register at the first shift definition for `DPCSSYS_CR1_RAWLANE2_DIG_IRQ_CTL_LANE_XCVR_MODE_IRQ_CLR`.

Major visible areas:

- Tail of RAWLANE0 FSM fast-RX/common-calibration fields, followed by RAWLANE0 interrupt, PMA crossbar, TX/RX control, and PCS/ATE override fields.
- RAWLANE1 PCS transmit/receive interface fields, reserved registers, ATE and equalization/termination controls, RX phase-2 calibration, FSM status/fast-path flags, interrupt controls, PMA crossbar fields, TX/RX control, and PCS/ATE override fields.
- RAWLANE2 PCS transmit/receive interface fields, reserved registers, ATE and equalization/termination controls, RX phase-2 calibration, FSM status/fast-path flags, and the beginning of interrupt controls.

## APIs And Macro Surface

The public surface is macro-only. Each field is exposed through the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these constants with matching register addresses from the DPCS 4.2.0 offset/address headers and with AMDGPU register helpers such as generated `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent bitfield utilities elsewhere in the driver.

Visible macro families include:

- `DPCSSYS_CR1_RAWLANE[0-2]_DIG_PCS_XF_TX_*`: PCS transmit-side override/input/output surfaces, including TX request/reset, TX rate, P-state, width, power state, clock mode, `tx2rx` loopback, electrical-idle, TX DCC, TX de-emphasis/pre/post/main cursor coefficients, termination, VBOOST, idle detect, and related bypass/override enable bits.
- `DPCSSYS_CR1_RAWLANE[1-2]_DIG_PCS_XF_RX_*`: PCS receive-side override/input/output/status surfaces, including RX request/reset, rate, P-state, width, power state, termination, adaptation request/disable, calibration request/disable, equalization modes and overrides, signal detect, PLL lock, LOS, EQ/FOM status, and RX-to-TX coefficient direction fields.
- `DPCSSYS_CR1_RAWLANE[1-2]_DIG_PCS_XF_ATE_*`: ATE-oriented RX/TX override controls for BIST, data enables, scan controls, PRBS/test-bus selections, forced idle, clock enables, and test-mode plumbing.
- `DPCSSYS_CR1_RAWLANE[0-1]_DIG_PMA_XF_*`: PMA interface override/in/out fields for lane mode, supersets, TX/RX PMA controls, MPHY controls, retune control, RX adaptation override, TX/RX resets, rate/divider state, power and DCC state, EQ update, and adaptation status.
- `DPCSSYS_CR1_RAWLANE[0-1]_DIG_TX_CTL_*` and `DPCSSYS_CR1_RAWLANE[0-1]_DIG_RX_CTL_*`: local TX/RX FSM, clock, data-enable override, LOS mask, OCLA, and continuous calibration/adaptation status fields.
- `DPCSSYS_CR1_RAWLANE[0-2]_DIG_FSM_*`: finite-state-machine controls and monitors, including FSM override control, memory/status monitor fields, one-bit fast RX/TX calibration phase indicators, common calibration status, fast flag aggregation, CR register/memory locks, TX DCC flags/status, TX EQ update flag, RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR1_RAWLANE[0-2]_DIG_IRQ_CTL_*`: per-lane IRQ status, clear, and mask fields for RX/TX reset/request, RX rate/P-state, RX adaptation request/disable, lane transceiver mode, RX phase-2 calibration request/disable, RX-to-TX serial loopback enable, and DCC on-demand events. RAWLANE2 IRQ definitions continue beyond this chunk.

## Control Flow

There is no runtime control flow in this chunk. The constants describe hardware bit positions and masks used by external code to implement control flow through MMIO operations.

The implied hardware programming flows are visible from the register groupings:

- PCS and PMA override registers let software force or mask lane-level TX/RX requests, resets, rates, widths, P-states, power states, loopback, electrical-idle, equalization, adaptation, and termination values before or during link bring-up.
- FSM registers expose lane state-machine override bits and status monitors. Consumers likely poll `*_STATUS_MON`, common-calibration `*_DONE`, DCC status, and fast flag bits while sequencing calibration and adaptation.
- IRQ registers separate event status, write/clear-style clear registers, and mask registers, implying consumers can enable a subset of lane events, observe status bits, and clear latched events after handling.
- TX/RX control blocks expose local FSM and clock controls plus OCLA enable points, suggesting debug/observability flows around lane state and continuous calibration/adaptation status.
- ATE and test override fields are intended for manufacturing, debug, or validation paths rather than ordinary display link operation, but the header itself does not enforce that separation.

## State Represented

The chunk models register state for several RAWLANE instances as bit-level constants:

- Lane control state: request/reset bits, rate selection, P-state, width, power state, divider state, transceiver mode, clock mode, and TX/RX direction-control fields.
- Calibration and adaptation state: fast RX startup/adapt/AFE/DFE/bypass/reference-level/IQ/VCO phases, continuous calibration/adaptation flags, common MPLL/RCAL init/done status, DCC flags/status, phase-2 calibration request/disable, and RX adaptation acknowledge/FOM fields.
- Override state: PMA/PCS override enable bits and override values for TX/RX request/reset/rate/P-state/width/power, loopback, electrical idle, termination, VBOOST, EQ modes, and RX data enable.
- Interrupt state: per-event IRQ status bits, matching `_CLR` bits, and mask bits, including broader `IRQ_MASK` fields and second TX-focused `IRQ_MASK_2` fields.
- Debug/test state: OCLA enable bits, ATE BIST/test-bus/scan/PRBS controls, forced TX/RX idle/data enables, and FSM memory/status monitor fields.
- Reserved fields: most 16-bit registers include explicit `RESERVED_*` shift and mask definitions, usually covering unused high bits such as `RESERVED_15_1`, `RESERVED_15_2`, or broader gaps.

## Dependencies

This header depends on the broader generated AMD ASIC register ecosystem:

- Matching DPCS 4.2.0 register address or offset definitions, likely in sibling generated headers, are required to pair these masks with actual MMIO addresses.
- AMDGPU display/link code must use the same macro naming convention to compose, update, and extract bitfields.
- Correctness depends on the hardware specification and generator inputs that produced both this `*_sh_mask.h` file and the corresponding offset/address file.
- Adjacent chunks are required for complete register definitions where this range begins or ends mid-register, and for comparing repeated RAWLANE blocks across all lane instances.

No local include, type, function, or global-data dependency is introduced by this chunk itself.

## Risks

- The line range starts with only `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP__RESERVED_15_1_MASK`; the field's comment and shift/mask for `FAST_RX_PWRUP` are outside the range. A per-file report must merge this with the previous chunk to avoid treating the register as incomplete.
- The line range ends after `DPCSSYS_CR1_RAWLANE2_DIG_IRQ_CTL_LANE_XCVR_MODE_IRQ_CLR__LANE_XCVR_MODE_IRQ_CLR__SHIFT`; its reserved shift and masks are outside the range.
- Many RAWLANE blocks are mechanically repeated. A generator or copy/paste mismatch between RAWLANE0, RAWLANE1, and RAWLANE2 would compile cleanly but could misprogram a lane field at runtime.
- The header cannot distinguish read-only status, write-one-to-clear, self-clearing, or ordinary read/write fields. Names such as `_IRQ_CLR`, `_STATUS`, `_DONE`, `_PENDING`, and `_OVRD` imply semantics that must be confirmed in register documentation or consumers.
- Most registers appear 16-bit-wide by mask shape, but the constants are represented as `L` suffixed integer masks. Consumer code must use the correct access width and avoid writing reserved bits when composing full register values.
- Debug/test fields such as ATE, OCLA, PRBS, BIST, scan, and forced idle controls are exposed with the same macro strength as normal operational controls. Incorrect use in production link setup could disrupt lane bring-up or calibration.
- Some fields encode multi-bit signed or range-like values, such as EQ deltas, TX coefficient controls, adaptation FOM, IQ phase offset, and lane number. This header only gives bit placement, not valid value ranges or encoding meaning.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP` and to identify the RAWLANE0 FSM register blocks immediately preceding `FAST_RX_VCO_WAIT`.
- Previous chunk: needed to determine whether RAWLANE0 has the same leading PCS transmit/receive blocks that RAWLANE1 and RAWLANE2 show in this range.
- Next chunk: needed to complete `DPCSSYS_CR1_RAWLANE2_DIG_IRQ_CTL_LANE_XCVR_MODE_IRQ_CLR` and the rest of RAWLANE2 IRQ clear/status definitions.
- Next chunk: likely continues RAWLANE2 IRQ, PMA, TX/RX control, and PCS/ATE definitions that would make RAWLANE2 comparable with RAWLANE0 and RAWLANE1.
- External consumers: needed to establish which fields are polled, which are written as commands, which are read-only status, and whether reserved masks are ever used for preservation during read-modify-write.
