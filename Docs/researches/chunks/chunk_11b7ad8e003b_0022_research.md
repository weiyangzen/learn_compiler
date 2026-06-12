# Chunk Research: chunk_11b7ad8e003b_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 51627-54054

## Scope and Role

This chunk is a generated-style AMD NBIO 6.1 register bitfield header segment. It contains only C preprocessor constants: `__SHIFT` values and matching `_MASK` values for fields in Synopsys DesignWare E12MP PCIe/PHY register groups under the `DWC_E12MP_PHY_X4_NS_X4_0` namespace.

The visible range starts in the tail of the common MPLLB bandwidth override register, then covers common MPLLB SSC override controls, complete per-lane RAWLANE0, RAWLANE1, and RAWLANE2 digital register mask blocks, and ends partway through RAWLANE3 `DIG_PCS_XF_TX_OVRD_IN`. There is no executable code in this chunk; its role is to provide symbolic bit positions and masks used by AMDGPU/NBIO code when composing, updating, or decoding MMIO register values.

## Visible API Surface

- Common PHY macros:
  - `RAWCMN_DIG_MPLLB_BW_OVRD_IN` tail fields expose the reserved high bits plus masks for MPLLB bandwidth override value and enable. The first two shift definitions for this register start before the requested range.
  - `RAWCMN_DIG_MPLLB_SSC_CTL_OVRD_IN` defines SSC range, fractional-N control, SSC clock select, and SSC control override enable fields.
  - `RAWCMN_DIG_MPLLB_SSC_EN_OVRD_IN` defines SSC enable override value, override enable, and reserved bits.
- RAWLANE0, RAWLANE1, and RAWLANE2 each expose the same generated digital lane register family:
  - `DIG_PCS_XF_TX_*` fields model PCS-to-transmit handshakes and overrides: pstate, low-power disable, width, rate, MPLLB select, MPLL enable, master MPLLA/MPLLB state, reset/request/detect-RX request override values/enables, VBOOST enable override, IBOOST level override, ACK, DETRX result, and enable control.
  - `DIG_PCS_XF_RX_*` fields model PCS-to-receive handshakes and overrides: request, reset, rate, width, pstate, low-power disable, CDR VCO low-frequency status, AFE/DFE adaptation enables, adaptation request/continuous controls, off-cancel continuous controls, RX LOS threshold override, reference and VCO load override values, ACK, CDR lock, signal detect, adaptation done/status, figure of merit, and TX precursor/main/post cursor direction values.
  - `DIG_PCS_XF_LANE_NUMBER` exposes the lane number field.
  - `DIG_FSM_*` fields expose per-lane FSM override, memory-address/status monitor, fast RX/TX/SUP step status, startup/adaptation/calibration status, VCO wait/calibration status, TX common mode/RXDET fast flags, and common-calibration status.
  - `DIG_AON_*` fields expose always-on analog/adaptation state: AFE ATT/CTLE/VGA offsets, DFE summer/phase/data/bypass/error offsets, RX phase adjustment linear/map values, MPLLA/MPLLB coarse tune, RX and TX RTUNE values, initial power-up completion, RX adaptation ATT/VGA/CTLE/DFE tap values, adaptation done, fast flag bits, slicer controls, lane common-calibration status, and `ADPT_CTL_0` through `ADPT_CTL_7` raw control bytes.
  - `DIG_IRQ_CTL_*` fields expose reset return request, RX reset/request/rate/pstate/adaptation-request/adaptation-disable IRQ status bits, matching clear bits, and an aggregate IRQ mask register for those sources.
  - `DIG_PMA_XF_*` fields expose PMA transfer/control signals: lane MPLLA/MPLLB enable override input/output, supervisor MPLLA/MPLLB state override and PMA input state, TX/RX request/reset override outputs, PMA ACK inputs, and lane RTUNE request.
  - `DIG_TX_CTL_*` fields expose TX FSM timing and RX detect allowance controls, plus TX clock enable and clock select.
  - `DIG_RX_CTL_*` fields expose RX control FSM enable, rate change in P1, RX LOS mask count, RX data enable override count, internal reference tracking count, and continuous off-cancel/adaptation status.
- RAWLANE3 is only partially visible. The chunk includes the comment and first 13 macros for `RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`: shift definitions for pstate, LPD, width, rate, MPLLB select, MPLL enable, master MPLLA/MPLLB state, override enable, reserved bits, and masks for pstate, LPD, and width. The remaining masks continue after this range.

Across the requested lines there are 2071 `#define` entries. Most visible register groups define paired `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants, with repeated lane instances differing only in `RAWLANE0`, `RAWLANE1`, `RAWLANE2`, or the partial `RAWLANE3` prefix.

## Control Flow

There is no runtime control flow in this header segment. Consumers include this file and use the macros as compile-time constants in register access expressions.

The implied use pattern is:

1. Select a PHY/NBIO register address from a companion offset/address header.
2. Use this chunk's `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants to pack, isolate, or update a field.
3. Perform the actual read, write, or read-modify-write through AMDGPU/NBIO register helpers outside this file.

Sequencing semantics are visible only through naming. For example, TX/RX PCS handshake groups pair input request/reset fields with output ACK/status fields; IRQ status registers pair with matching `_IRQ_CLR` and `IRQ_MASK` registers; PMA transfer groups pair override outputs with PMA ACK inputs; adaptation-related controls pair with adaptation status and FOM fields.

## State Model

- All state represented here is hardware register state, not C storage. The macros describe bit locations inside hardware registers, mainly 16-bit field layouts expressed as hexadecimal masks with an `L` suffix.
- The common `RAWCMN` state applies to shared MPLLB controls for the `X4_0` PHY instance, while the `RAWLANE*` state applies per lane.
- RAWLANE0, RAWLANE1, and RAWLANE2 are structurally parallel. This suggests generated register definitions for identical lane-local hardware blocks.
- Visible lane state is organized into protocol-facing PCS fields, PMA-facing transfer fields, always-on analog/adaptation fields, IRQ status/clear/mask fields, FSM monitor/status fields, and TX/RX control fields.
- Override registers consistently encode a value bit or value field plus a corresponding enable bit, such as reset/request overrides, SSC overrides, VCO/reference load overrides, lane MPLL override controls, and PMA TX/RX override outputs.
- Status and monitor registers expose hardware-observed state such as ACK, CDR lock, RX signal detect, adaptation completion, calibration status, fast FSM step completion, and IRQ pending state.
- Reserved fields are explicitly named and masked. Consumers should preserve reserved bits according to the hardware programming model rather than treating them as available storage.

## Dependencies and Integration Points

- This header depends on companion NBIO 6.1 offset/address headers for the actual register addresses. This chunk only defines field shifts and masks.
- Call sites likely combine these masks with AMDGPU register helper macros or inline field helpers that are outside the requested range.
- The `DWC_E12MP_PHY_X4_NS_X4_0` prefix ties this chunk to a specific PHY instance. Similar `X4_1`, `X4_2`, and `X4_3` namespaces appear elsewhere in the same oversized file and are needed for a whole-file view.
- The PCS TX/RX fields integrate with link bring-up, link-width/rate changes, low-power state transitions, RX detect, reset/request handshakes, and adaptation control code.
- The PMA transfer fields integrate with lower-level PHY analog controls for MPLLA/MPLLB state, lane enablement, TX/RX request/reset override, and RTUNE handshakes.
- The AON adaptation and calibration fields integrate with analog calibration, RX equalization/adaptation, DFE/AFE tuning, CDR/VCO/reference load management, and diagnostics.
- The IRQ status, clear, and mask fields integrate with interrupt handling or polling paths that report RX reset/request/rate/pstate/adaptation events.

## Risks and Invariants

- A shift or mask error in this file can silently program or decode the wrong hardware bit. The risk is elevated because the lane blocks are highly repetitive and visually similar.
- RAWLANE0, RAWLANE1, and RAWLANE2 should remain bit-layout identical unless the hardware specification intentionally diverges. Any difference across these generated blocks should be treated as suspicious until checked against the register database.
- Override value and override enable fields must be used together correctly. Setting an override enable with a stale value can force reset, request, adaptation, PLL, VCO, or PMA state unexpectedly.
- IRQ status, clear, and mask registers have similar names but different semantics. Using a status mask when writing a clear register, or using the wrong lane's IRQ clear bit, could drop events or leave interrupts asserted.
- Reserved masks such as `RESERVED_15_1_MASK`, `RESERVED_15_3_MASK`, and `RESERVED_15_13_MASK` are part of the hardware contract. Read-modify-write consumers should avoid changing reserved bits unless the hardware spec requires a fixed value.
- The chunk is bounded mid-register at both ends. Any generated parser or documentation merger must stitch adjacent chunks before making per-register completeness claims for `RAWCMN_DIG_MPLLB_BW_OVRD_IN` or `RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`.
- Many masks are narrow 16-bit values represented with a long integer suffix. Consumers should still use unsigned register-sized types to avoid sign or promotion surprises in generic bit helpers.

## Unresolved Cross-Chunk References

- Lines before 51627 contain the start of `RAWCMN_DIG_MPLLB_BW_OVRD_IN`, including the register comment and the `MPLLB_BW_OVRD_VAL__SHIFT` and `MPLLB_BW_OVRD_EN__SHIFT` definitions.
- Lines after 54054 contain the remaining `RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` masks and the rest of the RAWLANE3 register family.
- The companion offset/address definitions for these registers are outside this chunk.
- The driver code that consumes these macros for NBIO/PCIe PHY programming, lane bring-up, link training, IRQ handling, adaptation, and calibration is outside this chunk.
- Whole-file comparison is needed to confirm whether the `X4_0` lane groups in this chunk match the corresponding `X4_1`, `X4_2`, and `X4_3` PHY-instance groups elsewhere in the file.
