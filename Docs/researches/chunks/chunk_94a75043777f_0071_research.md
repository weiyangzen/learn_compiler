# Chunk Research: chunk_94a75043777f_0071

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 170834-173268

## Scope

This chunk is a generated-style slice of the DCN 3.2.0 shift/mask header. It defines C preprocessor constants for 16-bit bitfields under `C20_PHY_CR3_RAWLANE*` display PHY digital registers. The content is data-only: there are no functions, structs, enums, inline helpers, or executable statements.

The range starts in the middle of `C20_PHY_CR3_RAWLANE0_DIG_TX_PCS_XF_LANE_OVRD_IN_0`, showing only the later `_MASK` macros for that register. It then covers most of RAWLANE0 digital TX/RX PCS, firmware-transfer, PMA-transfer, IRQ, RX control, and FSM fields, then continues into RAWLANE1 with the same TX/RX register families. The range ends in the middle of `C20_PHY_CR3_RAWLANE1_DIG_RX_FW_XF_IN_0`; the final `RESERVED_15_6_MASK` for that register appears after the requested range.

This chunk contains 2,127 visible `#define` lines and register-comment markers for 227 RAWLANE0 register groups plus 81 RAWLANE1 register groups.

## APIs And Data Defined

- The public API is a set of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Every macro expands to an integer literal used by register field extraction/update helpers. Shift values are small bit positions such as `0x0`, `0x8`, or `0xf`; masks are 16-bit literals with an `L` suffix, such as `0x0001L`, `0x00FFL`, or `0xFFF0L`.
- Field layout is register-comment scoped. A comment like `//C20_PHY_CR3_RAWLANE0_DIG_TX_PCS_XF_OVRD_IN_1` is followed by all visible shift macros and mask macros for that register.
- The RAWLANE0 TX PCS groups define lane loopback, link number, reset/request handshakes, power state, low-power disable, data enable, inversion, clock-ready, beacon, MPLL enable, deskew, recalibration controls, context selection, ack/detect outputs, and context configuration fields.
- The RAWLANE0 TX firmware-transfer groups define firmware override/input/output handshakes, lane number, rate/width/voltage/equalization controls, clocking, link-training coefficient controls, and firmware ack state.
- The RAWLANE0 TX IRQ groups define mask, enable, status, and clear fields for TX rate, request, reset, RX-to-TX parallel loopback enable/disable, retune, termination-control, and lane-transceiver-mode events.
- The RAWLANE0 TX control and PMA-transfer groups define FSM policy bits, TX clock selection, off-channel continuous status, rate IRQ ack, TX termination code, firmware power-up completion, MPLLA/MPLLB restart calibration enables, lane MPLL overrides, support state, PMA reset/request overrides, ACK, and RTUNE handshake bits.
- The RAWLANE0 RX PCS and firmware-transfer groups define reset/request, pstate/lpd/data/invert, CDR SSC, adapt request/progress, margin IQ/VDAC, margin clear/progress, recalibration, loopback, context config, equalization settings, CDR/VCO, width/rate, signal detect thresholds, RX valid, adaptation ack/FOM, TXPRE/TXMAIN/TXPOST direction, RX clock control, and ack fields.
- The RAWLANE0 RX IRQ and RX control groups define interrupt mask/enable/status/clear fields for reset, request, rate, pstate, adaptation, termination, and margining events; RX termination/adaptation/status fields; phase-adjust and margin-delta/status/error fields; IQ code read/write fields; and RX FSM interrupt enables.
- The RAWLANE0 FSM groups define FSM override/jump controls, breakpoint registers, address/status monitors, firmware configuration stage flags, scratch registers 0-11, CR locks, fast-path controls, skip-calibration controls for TX/RX startup/rate/continuous phases, and RX calibration status.
- The RAWLANE1 section begins at `C20_PHY_CR3_RAWLANE1_DIG_TX_PCS_XF_LANE_OVRD_IN_0` and repeats the same broad TX/RX PCS, firmware-transfer, PMA-transfer, IRQ, and control register shape through the partial `C20_PHY_CR3_RAWLANE1_DIG_RX_FW_XF_IN_0`.

## Control Flow

There is no runtime control flow inside this chunk. The macros affect control flow indirectly through the code that includes this generated header and uses token-pasted field names in MMIO helpers.

The typical consuming flow is:

1. A DCN 3.2 source file includes `dcn_3_2_0_offset.h` and this matching `dcn_3_2_0_sh_mask.h`.
2. Register tables or field-update helpers refer to a symbolic register and field name.
3. Helper macros paste the register/field tokens into `__SHIFT` and `_MASK` macro names.
4. MMIO read/modify/write code uses the mask to clear or extract the field and the shift to place the caller-provided value.

For this chunk specifically, the downstream control surfaces are PHY lane bring-up, TX/RX reset/request/ack handshakes, firmware/PCS/PMA transfer boundaries, IRQ enable/clear/status handling, RX adaptation/margining, TX/RX clock and calibration policy, and FSM debug/override sequencing.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to update hardware register fields. A wrong value changes which bits are read, set, cleared, or preserved.
- The visible state domains include TX lane loopback/link selection, TX and RX power state, lane reset/request/ack signaling, PMA/MPLL enable state, TX/RX clock gating, firmware-mediated lane configuration, RX adaptation, RX margining, termination codes, DCC/CDR/equalization settings, IRQ latch/clear state, and firmware FSM/debug state.
- Many registers follow paired value/enable semantics, such as `*_OVRD_VAL` with `*_OVRD_EN`, or signal bits with corresponding override-enable bits. Consumers must set both the value and the enable field when forcing hardware state.
- IRQ groups use separate mask, enable, status, and clear registers. The clear-register field names sometimes differ from the status name, for example `RTUNE_CLR`, `TX_TERM_CTRL_CLR`, and `LANE_XCVR_MODE_CLR`.
- Reserved fields are explicitly masked in the header. Register updates must preserve reserved bits unless the hardware programming model says otherwise.

## Dependencies

- Direct include users visible in this repository include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`; it provides the register offsets that pair with these field definitions.
- Register access depends on AMD display MMIO helpers and macro layers that combine register offsets with `_MASK` and `__SHIFT` field macros.
- The semantic contract depends on the ASIC register database or generator that produced this file. This chunk does not include that source database.
- Neighbor chunks define the preceding/following fields for partial registers and the rest of RAWLANE1 and later lane instances.

## Risks And Invariants

- The primary invariant is exact bitfield fidelity. A one-bit shift or mask error can silently program a different hardware control.
- The start boundary is partial: `C20_PHY_CR3_RAWLANE0_DIG_TX_PCS_XF_LANE_OVRD_IN_0` begins before this chunk, so local analysis cannot see its initial shift macros and first mask fields.
- The end boundary is partial: `C20_PHY_CR3_RAWLANE1_DIG_RX_FW_XF_IN_0__RESERVED_15_6_MASK` is outside this chunk at the next line.
- RAWLANE0 and RAWLANE1 blocks are mostly copy-structured. Copy/paste or generator drift between lane instances can compile cleanly while targeting the wrong lane instance or exposing a mismatched field layout.
- Several protocols have separate control, override, status, and clear registers with similar names. Mixing an override field with a live input/status field would create incorrect control flow at the hardware boundary.
- Reserved masks occupy large portions of many 16-bit registers. Write helpers that do not mask values correctly could write reserved bits.
- Debug/FSM override fields such as `FSM_OVRD_EN`, `FSM_CMD_START`, breakpoints, skip-calibration bits, and fast-path bits are high-risk because they can bypass normal firmware sequencing.
- Interrupt status and clear fields are single-bit and repetitive. Mistakes in token-pasted names or clear/status pairing can leave interrupts stuck, prematurely acknowledged, or masked.

## Unresolved Cross-Chunk References

- The complete definition of `C20_PHY_CR3_RAWLANE0_DIG_TX_PCS_XF_LANE_OVRD_IN_0` starts before line 170834.
- The complete definition of `C20_PHY_CR3_RAWLANE1_DIG_RX_FW_XF_IN_0` continues after line 173268.
- RAWLANE1 RX firmware output, RX IRQ, RX control, RX PMA, FSM, and any later lane-instance definitions are outside this chunk.
- The corresponding register offsets and base indexes are in `dcn_3_2_0_offset.h`, not this requested range.
- Call sites that actually use these C20 PHY fields are not visible in this chunk; only include-level dependencies were checked.
- Hardware reset values, legal enumerations for multi-bit fields such as `PSTATE`, `RATE`, `WIDTH`, `MARGIN_IQ`, `MARGIN_VDAC`, `CNTX_SEL`, and FSM jump addresses are not documented in this header slice.
