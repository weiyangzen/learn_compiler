# Chunk Research: chunk_0ef54f8368d3_0086

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 207335-209772

## Scope

This chunk is a late slice of the generated DCN 3.2.0 shift/mask header. It contains C preprocessor constants for 16-bit bitfield positions and masks in the `C20_PHY_CR4_RAWLANE*` PHY register namespace.

The range is data-only. It has no structs, enums, functions, inline helpers, executable statements, or include-guard logic. It starts in the middle of the `C20_PHY_CR4_RAWLANE1_DIG_FSM_SKIP_RX_DCC_RANGE_STARTUP_CAL` register definition, covers the end of RAWLANE1 RX FSM skip/status fields, the full visible RAWLANE2 TX/RX PCS/FW/IRQ/CTL/PMA/FSM field groups, the beginning of analogous RAWLANE3 TX and RX PCS groups, and ends in the middle of `C20_PHY_CR4_RAWLANE3_DIG_RX_FW_XF_OVRD_IN_1`.

## APIs And Data Defined

- The public surface is a set of `#define` constants named like `C20_PHY_CR4_RAWLANE<n>_DIG_<block>_<register>__<field>__SHIFT` and `C20_PHY_CR4_RAWLANE<n>_DIG_<block>_<register>__<field>_MASK`.
- The chunk contains 2,126 `#define` lines grouped by 312 register comment markers.
- Each register field usually has a paired `__SHIFT` value and `_MASK` value. The masks are 16-bit literals with an `L` suffix, commonly single-bit masks such as `0x0001L`, multi-bit masks such as `0x00F0L`, or reserved high-bit masks such as `0xFFF0L`.
- `RESERVED_*` fields are explicitly defined beside functional fields. Consumers can use them for full register layout awareness, but driver code should normally avoid programming reserved bits.

Major visible register families include:

- RAWLANE1 FSM tail: RX startup calibration skip bits for DCC range, VGA, CTLE, ATT, RX margining, and `RST_CAL_DONE` status.
- RAWLANE2 TX PCS interface: lane loopback/link-number override inputs, reset/request/pstate/LPD/data/invert/clock-ready/beacon/MPLL controls, MPLLA/MPLLB master state controls, detect-RX request, deskew, recalibration force/skip, context selection, ACK and detect-result outputs, and TX context configuration for rate, width, alignment, MPLLB select, VREG/VBOOST, IBOOST, KR drive, DCC, termination, and unique ID.
- RAWLANE2 TX firmware interface: override and non-override reset/request/pstate/LPD/rate/MPLL/deskew inputs, firmware ACK output, lane number, and simple in/out handshake fields.
- RAWLANE2 TX IRQ/control/PMA: masks, enable flags, individual IRQ and clear bits for TX rate/reset/request, parallel loopback enable/disable, RTUNE, termination control, transceiver mode, FSM control bits, clock selection, off-cancellation status, rate IRQ ACK, term code, firmware power-up done, MPLLA/MPLLB restart calibration enable, PMA lane/supervisor overrides, PMA ACK, RTUNE request/ack.
- RAWLANE2 RX PCS/firmware/IRQ/control/PMA/FSM: reset/request/pstate/LPD/data/invert/CDR SSC/adaptation/margining/recalibration/context fields, RX equalizer and CDR context configuration, firmware adaptation ACK/FOM and TX tap direction fields, RX IRQ masks/enables/status/clear fields for reset/request/rate/pstate/adaptation/termination/margin events, RX control/status fields for term code, adaptation mode/selection, PPM drift, CDR detect, IQ/phase adjustment, margin status/error, FSM controls, IQ code read/write/update enables, PMA transfer fields, and many FSM fast/skip calibration controls.
- RAWLANE3 beginning: analogous TX PCS/FW/IRQ/CTL/PMA field definitions and the beginning of RX PCS context configuration through `RX_FW_XF_OVRD_IN_1` shifts.

## Control Flow

There is no runtime control flow in this chunk. These definitions affect execution only through macro expansion in DCN 3.2 code that reads, writes, or updates MMIO registers.

The typical consuming flow is:

1. A DCN 3.2 source file includes `dcn_3_2_0_sh_mask.h` with the matching offset header.
2. Register helper macros paste a symbolic register and field name into the generated `__SHIFT` and `_MASK` identifiers.
3. The mask and shift are passed to field-update helpers that clear, shift, and insert values into MMIO register words.
4. Hardware-facing control flow then proceeds according to the programmed PHY lane state: reset/request handshakes, ACK polling, IRQ clear/enable behavior, firmware handoff, PCS/PMA overrides, TX/RX calibration skips, and RX adaptation or margining state.

Because this header only supplies constants, any branch, loop, polling, timeout, or IRQ handling logic is outside the requested range.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware bit layouts for DCN 3.2 PHY CR4 raw lanes, especially RAWLANE2 and the start of RAWLANE3.
- Downstream state affected by consumers includes TX/RX lane reset and request state, pstate/low-power/data-enable/inversion controls, PLL/MPLL and deskew controls, RX detect and loopback controls, firmware-visible lane handshakes, IRQ mask/status/clear latches, PMA supervisor overrides, TX termination and RTUNE state, RX adaptation/equalization/CDR settings, margining status/error state, and FSM calibration skip/fast-mode behavior.
- The override pattern is a key state convention: many registers pair a value field with an `*_OVRD_EN` field. Setting the value without its override-enable bit, or setting override-enable with a stale value, can produce different hardware behavior.
- Most registers are 16-bit layouts. Reserved masks fill the unused bits and show that several functional fields occupy narrow bit ranges inside a full register word.

## Dependencies

- The matching offset/address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`; this chunk defines only field positions and masks, not register addresses.
- Direct include users found in the tree include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`.
- Practical use depends on AMD display register helpers and token-pasting macros that combine `mm`/`reg` offsets with `__SHIFT` and `_MASK` field symbols.
- The constants are ASIC-generation data. Neighbor RAWLANE1, RAWLANE3, and later RAWLANE blocks outside this chunk are part of the same generated hardware contract.

## Risks And Invariants

- The chunk boundaries are not syntactically independent register groups. Line 207335 starts after the first shift macro for `C20_PHY_CR4_RAWLANE1_DIG_FSM_SKIP_RX_DCC_RANGE_STARTUP_CAL`, and line 209772 ends before the remaining shifts and all masks for `C20_PHY_CR4_RAWLANE3_DIG_RX_FW_XF_OVRD_IN_1`.
- Field names, lane numbers, and suffixes are API-significant. Token-pasting consumers rely on exact spellings such as `__SHIFT`, `_MASK`, `OVRD_EN`, `IRQ_CLR`, and `RESERVED_15_*`.
- Shift/mask consistency is the main invariant. A mask must cover the bits implied by its shift and field width; if either side is changed independently, register-update helpers can write the wrong bits.
- Lane-instance repetition is intentional. RAWLANE2 and RAWLANE3 definitions are near duplicates with lane-number substitutions; editing one lane without the corresponding generated lane can create subtle per-lane behavior differences.
- Override-enable fields create operational risk. Incorrectly forcing reset, request, PLL state, deskew, loopback, recalibration, or adaptation fields can wedge link training or leave firmware/hardware handshakes inconsistent.
- IRQ clear fields are separate from IRQ status and mask fields. Confusing status, mask, enable, and clear macros can either lose events or leave interrupt sources latched.
- Reserved-bit masks should not be treated as permission to write reserved bits. They document layout, but hardware programming should preserve reserved values unless an established helper intentionally masks them out.

## Unresolved Cross-Chunk References

- The complete `C20_PHY_CR4_RAWLANE1_DIG_FSM_SKIP_RX_DCC_RANGE_STARTUP_CAL` definition starts at line 207333, before this chunk.
- The complete `C20_PHY_CR4_RAWLANE3_DIG_RX_FW_XF_OVRD_IN_1` definition continues after line 209772, including `WIDTH_OVRD_EN`, `DFE_BYPASS`, `DFE_BYPASS_OVRD_EN`, reserved shift, and all masks.
- The register offsets for every field group are outside this chunk in `dcn_3_2_0_offset.h`.
- The actual read/write sequences, timeouts, IRQ handlers, and firmware protocols that consume these fields are outside this generated header.
- The generator or authoritative hardware specification that produced these masks and shifts is not visible in this range.
