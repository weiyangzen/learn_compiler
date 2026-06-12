# Chunk Research: chunk_ae95f1b422f7_0045

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 107637-110075

## Scope

This chunk is a generated-style section of the DCN 3.2.0 shift/mask header. It exports preprocessor constants for bit positions and bit masks of C20 PHY CR1 raw-lane digital registers. There are no functions, structs, enums, storage objects, inline helpers, conditionals, or executable statements in this line range.

The visible range contains 2,125 `#define` lines and 314 register comment markers. It is almost entirely made of paired `__SHIFT` and `_MASK` constants; within this exact chunk there are 1,060 shift constants and 1,065 mask constants because both chunk boundaries split register groups.

The chunk begins in the tail of `C20_PHY_CR1_RAWLANE2_DIG_TX_PCS_XF_OVRD_IN_1` mask definitions, then covers most rawlane2 TX/RX PCS, firmware-transfer, interrupt, control, PMA-transfer, and FSM fields. It then starts rawlane3 with TX PCS/FW/IRQ/control/PMA fields and continues through rawlane3 RX PCS/FW fields. The final line is only the first shift definition for `C20_PHY_CR1_RAWLANE3_DIG_RX_IRQ_CTL_IRQ_MASK`; the rest of that register's fields are outside this chunk.

## APIs And Data Defined

The API surface is the macro naming convention:

- `C20_PHY_CR1_RAWLANE<N>_DIG_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`: bit offset for a hardware register field.
- `C20_PHY_CR1_RAWLANE<N>_DIG_<BLOCK>_<REGISTER>__<FIELD>_MASK`: bit mask for the same field.
- Register comment markers such as `//C20_PHY_CR1_RAWLANE2_DIG_TX_PCS_XF_IN_1` group the generated macros by hardware register.

Major register families visible in this chunk:

- `RAWLANE2` TX PCS transfer registers: override input/output fields for reset, request, P-state, low-power detect, data enable, polarity invert, clock ready, beacon, MPLL state, RX detect request/result, deskew, recalibration force/skip, context selection, ACK, and TX context configuration.
- `RAWLANE2` TX FW transfer registers: firmware-facing override/input/output fields for reset, request, P-state, LPD, rate, MPLLB selection, MPLL enable/state, TX clock enable, deskew, lane number, and ACK.
- `RAWLANE2` TX IRQ/control registers: reset-return request, interrupt mask/enable/status/clear fields for TX rate/reset/request, RX-to-TX parallel loopback enable/disable, retune, TX termination control, and lane transceiver mode; TX FSM control fields for rate/width/VCO/misc/term/DCC/IBOOST/OFFCAN IRQ enables, clock control, off-cancel continuation status, rate IRQ ACK, term code, firmware power-up done, and MPLLA/MPLLB resistor calibration enables.
- `RAWLANE2` TX PMA transfer registers: lane and supervisor override fields for MPLLA/MPLLB lane enables and states, RX-to-TX loopback, TX request/reset, ACK, retune request/ACK, and PMA supervisor state inputs.
- `RAWLANE2` RX PCS/FW/PMA/control registers: reset/request, P-state, LPD, data enable, invert, CDR SSC enable, adapt request/progress, margin IQ/VDAC controls, margin progress/error clear, recalibration bank and loopback select, RX valid, context configuration for equalization, CDR, signal detect, termination, DCC, VREG bypass, adaptation, off-cancel, unique ID, firmware ACK/FOM/TX pre-main-post direction, RX clocks, and PMA ACK/reset/request override fields.
- `RAWLANE2` RX IRQ/control registers: interrupt mask/enable/status/clear fields for reset, request, rate, P-state, adaptation request/disable, termination, margin global/start/error/init/finish events, plus RX control/status surfaces for term code, off-cancel/adaptation status, adaptation mode/selection, PPM drift, CDR detect, PMA misc, adaptation FOM/error/readback values, phase-adjust tables, margin deltas/status/error, RX FSM IRQ enables, rate IRQ ACK, and IQ/phase update controls.
- `RAWLANE2` DIG FSM registers: FSM override/jump/bank control, command/status monitoring, memory breakpoints, firmware configuration stage, scratch registers 0-11, CR register/memory locks, fast-path controls, and a large set of one-bit skip/fast controls for TX/RX startup, power-up, DCC, adaptation, VCO, signal detect, VGEN, IQ, DFE, CTLE, VGA, phase, buffer, margining, and RX calibration status.
- `RAWLANE3` TX PCS/FW/IRQ/control/PMA registers: a repeated instance of the same TX-facing pattern visible for rawlane2, beginning with lane override/input fields and continuing through TX PMA retune fields.
- `RAWLANE3` RX PCS/FW registers: a repeated instance of the RX PCS/FW pattern through `C20_PHY_CR1_RAWLANE3_DIG_RX_FW_XF_OUT_0`, ending just as `RAWLANE3_DIG_RX_IRQ_CTL_IRQ_MASK` begins.

Most registers in this section are 16-bit field maps. Many fields are single-bit enables or status bits, while several multi-bit fields use compact masks such as context selection, rate, width, term control, equalization settings, CDR/VCO/load values, margin deltas, PPM drift, FSM jump address, and firmware scratch values.

## Control Flow

There is no runtime control flow in this chunk. The header has no `#if`, `#ifdef`, macro function bodies, loops, or include-order decisions in the requested range.

The only ordering is register-map order:

1. Finish a rawlane2 TX PCS override register from the previous chunk.
2. Define rawlane2 TX PCS/FW/IRQ/control/PMA fields.
3. Define rawlane2 RX PCS/FW/IRQ/control/PMA fields.
4. Define rawlane2 digital FSM control/status/debug/calibration fields.
5. Start rawlane3 and repeat the TX PCS/FW/IRQ/control/PMA field map.
6. Define rawlane3 RX PCS/FW fields until the first RX IRQ mask field.

Runtime sequencing, polling, delays, lock ordering, and register writes live in the AMDGPU/DCN/DPCS consumer code that includes this header and combines these masks with register offsets.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate software state, acquire locks, or emit code.

The constants indirectly affect hardware state when consumers use them with register access helpers. The hardware surfaces represented here can control or observe:

- PHY lane reset/request/ACK handshakes between PCS, firmware, PMA, and supervisor paths.
- Transmit lane data enable, polarity, beacon, MPLL state, deskew, RX detect, retune, term code, and calibration paths.
- Receive lane CDR, equalization, DFE/CTLE/VGA/AFE adaptation, CDR SSC, signal detect, PPM drift, margining, loopback, and RX-valid paths.
- Interrupt mask/enable/status/clear state for lane rate, reset, request, adaptation, margining, retune, term control, loopback, and transceiver mode events.
- Firmware-visible state through lane number, scratch registers, FW configuration stage, FW power-up done, adapt FOM/ACK, and TX pre/main/post direction indicators.
- Internal digital FSM behavior through jump/override/breakpoint controls, CR locks, fast-path bits, and calibration skip controls.

Incorrect field masks or shifts in this range would not fail at compile time if the macro names remain present; instead, the driver could write the wrong bit, fail to clear an interrupt, poll the wrong status bit, or program a PHY calibration/override field with a corrupted value.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h` supplies corresponding register address macros. For example, the offset header contains `ixC20_PHY_CR1_RAWLANE2_DIG_TX_IRQ_CTL_IRQ_MASK`, `ixC20_PHY_CR1_RAWLANE2_DIG_RX_IRQ_CTL_IRQ_MASK`, `ixC20_PHY_CR1_RAWLANE3_DIG_TX_IRQ_CTL_IRQ_MASK`, and `ixC20_PHY_CR1_RAWLANE3_DIG_RX_IRQ_CTL_IRQ_MASK`.
- DCN 3.2 display and GPU code includes this shift/mask header from files such as `amdgpu/gmc_v11_0.c`, `display/dmub/src/dmub_dcn32.c`, `display/dc/irq/dcn32/irq_service_dcn32.c`, `display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, `display/dc/gpio/dcn32/hw_translate_dcn32.c`, `display/dc/gpio/dcn32/hw_factory_dcn32.c`, and `display/dc/resource/dcn32/dcn32_resource.c`.
- Register access helpers in AMD display code depend on the generated split between offset macros and shift/mask macros. This chunk only supplies field layout; it does not identify the MMIO address by itself.
- The sibling generated header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h` contains matching-looking C20 PHY rawlane2/rawlane3 field definitions, indicating this DCN header is aligned with DPCS register metadata for the same PHY register space.
- Hardware documentation or the register database generator is an external dependency. The source alone shows bit positions and masks but not the semantic access type of each field, reset values, timing requirements, or legal value ranges beyond mask width.

## Risks And Invariants

- Boundary risk: line 107637 starts with masks for `C20_PHY_CR1_RAWLANE2_DIG_TX_PCS_XF_OVRD_IN_1`; that register's comment and shift definitions are in the previous chunk.
- Boundary risk: line 110075 starts `C20_PHY_CR1_RAWLANE3_DIG_RX_IRQ_CTL_IRQ_MASK` with only `RX_REQ_IRQ_MSK__SHIFT`. The rest of that register's shifts and all of its masks continue after this chunk.
- The generated invariant is that every real field should have a matching `__SHIFT` and `_MASK` constant with compatible bit position and width. This chunk is not self-contained at both ends, so simple per-chunk shift/mask count checks report an imbalance.
- Many register groups are repeated between `RAWLANE2` and `RAWLANE3`. A wrong lane number in a macro name would silently target a different physical lane's field layout in consumer code.
- Many TX and RX field names differ only by direction or suffix, such as `REQ`, `ACK`, `RESET`, `RATE`, `TERM_CTRL`, `ADAPT`, and `MARGIN`. Automated edits or hand patches could easily substitute a TX mask for an RX mask or vice versa.
- `OVRD_VAL` and `OVRD_EN` fields usually appear in pairs. Programming a value bit without the matching enable bit, or using the enable bit as the value mask, would produce confusing hardware behavior.
- IRQ registers include separate mask, enable, status, and clear forms. Confusing status and clear masks can leave interrupts stuck or clear events prematurely.
- Many reserved fields are explicitly masked. Consumers should preserve reserved bits unless the surrounding register access helper intentionally writes a full generated value.
- FSM controls include jump, override, breakpoint, lock, fast, and skip controls. These are high-risk debug/calibration controls because incorrect writes could bypass hardware calibration or force unexpected FSM behavior.
- Multi-bit fields such as `RATE`, `WIDTH`, `CNTX_SEL`, `TERM_CTRL`, `IBOOST_LVL`, `EQ_*`, `CDR_*`, `VCO_LD_VAL`, `PPM_DRIFT`, and margin values require callers to shift and mask values correctly; these macros do not validate value ranges.

## Unresolved Cross-Chunk References

- The full definition of `C20_PHY_CR1_RAWLANE2_DIG_TX_PCS_XF_OVRD_IN_1` starts before line 107637. This chunk only sees its final masks for clock-ready, beacon, MPLL enable, and reserved bit 15.
- The complete `C20_PHY_CR1_RAWLANE3_DIG_RX_IRQ_CTL_IRQ_MASK` definition continues after line 110075, including the rest of the RX IRQ mask shifts and all matching masks.
- Earlier rawlane0/rawlane1 and later rawlane3 RX IRQ/control/PMA/FSM fields are outside this chunk, so cross-lane consistency can only be partially checked here.
- Register offsets, base selection, and addressing details are in `dcn_3_2_0_offset.h`, not in this chunk.
- Access semantics such as read-only, write-one-to-clear, write-protected, sticky status, reset value, and required sequencing are not encoded in these macros.
- The file-level license, include guard, preceding generated sections, following generated sections, and final `#endif` are outside the requested range.
