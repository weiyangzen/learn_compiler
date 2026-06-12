# Chunk Research: chunk_22efca3b043a_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 117412-118975

## Scope

This chunk is the final slice of the generated NBIO 7.0 shift/mask header. It starts mid-register with the trailing `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN_MASK` definition from the preceding PCIe downport block, covers the complete `LTR_MSG_INFO_FROM_EP` field definition, and then defines bit shifts and masks for several NBIO/RCC/BIF/GDC/SYSHUB address blocks through the file-closing `#endif`.

The range is data-only C preprocessor content. It contains no structs, enums, functions, inline helpers, executable statements, or runtime branches. The API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, grouped by register comments and address-block comments.

## APIs And Data Defined

- The chunk exposes register-field constants for generated NBIO consumers. Each field normally has a `__SHIFT` value and a matching `_MASK` value, for example `RCC_BUS_CNTL__PMI_IO_DIS__SHIFT` and `RCC_BUS_CNTL__PMI_IO_DIS_MASK`.
- Single-field whole-register definitions appear for scratch, mailbox data, reserved, config size, message data, and timer registers, commonly with shift `0x0` and mask `0xFFFFFFFFL`.
- The first line is only the mask half of `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN`; its shift half is immediately before this chunk.
- The final visible lines close out `SYSHUB_MMREG_IND_NIC400_4_AMIB_0_FN_MOD` and the header include guard with `#endif`.

Major visible register families include:

- RCC PF/VF and root-complex control: SR-IOV invalid access/doorbell error logging, doorbell aperture enable, config memory/reserved fields, IOV function identifier, error interrupt enable, BACO request disable, reset enable, VDM support, peer register ranges, bus control, VGA/config apertures, XDMA aperture bounds, feature-control error handling, bus-number capture/list/autoupdate, host bus number, peer framebuffer offsets, common link PM/LTR control, endpoint requester-ID restore, LTR switch latency, and multi-host arbitration.
- BIF/BX PF registers: indirect MM access disable, PCIe bus behavior, scratch registers, reset enables, config-register MM access, link training, interrupt dummy-read behavior, CLKREQB pad control, BIF feature controls, doorbell behavior and interrupts, framebuffer read/write enable, busy delay, VF transaction-pending bitmaps, BACO control and exit timers, memory type, SMU VDDGFX power status, VDDGFX register compare/stall windows for GFX0-GFX5 and reserved windows, framebuffer compare enables, global doorbell apertures, HDP flush remap addresses, ring-buffer control/base/pointers/writeback address, mailbox index, GPUIOV config sizes, and pad controls.
- BIF PF/VF status and mailbox registers: BME-low DMA status/clear, unsupported atomic-operation logging and clear bits, self-ring GPA aperture base/control, HDP register/memory coherency flush controls, per-engine HDP flush request/done bits for CP0-CP9 and SDMA0-SDMA1, master/slave transaction-pending bits, transmit/receive mailbox data buffers, mailbox valid/ack handshakes, mailbox interrupt enable, and VM/HV compact mailbox data/valid/ack fields.
- GDC block registers: SDP disconnect hysteresis for normal and SOCCLK paths, SHUB non-PF request handling, reserved words, SDMA/IH/MMSCH doorbell ranges, ATDMA WRR arbitration and VC weights, doorbell fence enable, S2A doorbell 64-bit support disable bits, AXI host completion disable, and GDC power-gating reset select.
- RCC BIFDEC2 MSI-X table fields: three graphics MSI-X vector address-low/address-high/message-data/control groups and PBA pending bits for vectors 0-2.
- SYSHUB indirect registers: SOCCLK and SHUBCLK deep-sleep controls for HST CL0-CL7, DMA CL0-CL7, and the SYSHUB clock domain; deep-sleep timers; BGEN bypass/immediate controls; DMA QoS min/max controls; repeated DMA client controls for reset-on-FLR, reset-on-link-reset, static QoS override, and read/write WRR weights; HST client reset controls; SYSHUB clock-gating control, transaction-idle status for PF and VF0-VF15, HP timer, MGCG controls, CPF doorbell reset, scratch register, and client mask disables.
- NIC400 fabric controls: repeated `read_iss_override` and `write_iss_override` masks for NIC400 ASIB/AMIB interfaces across NIC400_0, NIC400_1, NIC400_2, NIC400_4, and NIC400_5.

## Control Flow

There is no direct control flow in this chunk. The definitions are compile-time inputs to driver code that performs MMIO register updates.

The typical consuming flow is:

1. AMDGPU/NBIO code includes this mask header together with the matching NBIO 7.0 offset header.
2. Register helper macros select a register offset from the offset header and combine values using these `__SHIFT` and `_MASK` constants.
3. MMIO read/modify/write helpers clear a field with the mask and insert a shifted value, or test status bits with the mask.
4. Hardware state changes occur in the downstream MMIO access, not in this header.

Because these constants gate how values are packed into hardware registers, a wrong mask or shift can indirectly alter PCIe, SR-IOV, doorbell, reset, BACO, HDP flush, MSI-X, mailbox, power-management, QoS, or SYSHUB clocking control flow in consumers.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants describe mutable hardware state fields for NBIO, BIF, RCC, GDC, and SYSHUB registers.
- Status-style state includes invalid SR-IOV access, doorbell read/access interrupts, BME-low DMA, unsupported atomics, HDP flush completion, transaction pending, mailbox valid/ack, MSI-X pending bits, VDDGFX power-off status, and SYSHUB PF/VF transaction idle bits.
- Control-style state includes interrupt enables/clears, reset enables, BACO entry/exit behavior, aperture enables and bounds, peer framebuffer offsets, bus-number matching, doorbell routing/ranges/fencing, HDP flush request bits, ring-buffer configuration, mailbox interrupt enables, QoS controls, deep-sleep/clock-gating enables, and NIC400 issuing overrides.
- Many repeated fields encode arrays or instances in a single register family, such as peer0-peer3 framebuffer offsets, GFX0-GFX5 VDDGFX ranges, CP0-CP9 HDP flush request/done bits, VF0-VF15 SYSHUB idle bits, and repeated DMA/HST client controls.

## Dependencies

- This file is a generated shift/mask companion to the NBIO 7.0 register offset headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/`.
- Consumers need the matching register offset definitions to know which MMIO address each register name maps to; this chunk only supplies field position and mask constants.
- AMDGPU/NBIO register helpers depend on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention for token-pasting and field-update macros.
- Runtime users are expected in AMDGPU NBIO, PCIe/BIF, SR-IOV, doorbell, BACO, HDP, MSI-X, mailbox, and power-management code paths rather than in this header.
- Address-block comments identify generated hardware regions: `nbio_nbif0_rcc_dev0_BIFPFVFDEC1`, `nbio_nbif0_rcc_dev0_BIFDEC1`, `nbio_nbif0_bif_bx_pf_BIFDEC1`, `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, `nbio_nbif0_gdc_GDCDEC`, `nbio_nbif0_rcc_dev0_BIFDEC2`, and `syshub_mmreg_ind_syshubind`.

## Risks And Invariants

- Numeric fidelity is the central invariant. A changed shift or mask can compile cleanly but set, clear, or test the wrong hardware bit.
- Shift/mask pairing matters. Most fields have exactly one shift and one mask with consistent names; validators must allow this chunk's opening dangling `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN_MASK` because its shift is outside the line range.
- The final `#endif` is part of the whole-file include guard. Removing or moving it would break the complete header, while treating this chunk as a standalone header would be incorrect because the guard opens earlier.
- Repeated register families are intentionally regular. Copy/paste or generator mistakes in instance numbers, field names, or bit positions can be hard to detect because many registers share identical bit layouts.
- Whole-register masks such as `0xFFFFFFFFL` are intentional for data, scratch, reserved, base, and mailbox payload registers; they should not be assumed to mean unknown field semantics.
- Status-and-clear registers often place status bits in low positions and clear bits in high positions, for example BIF doorbell interrupts and atomic error logging. Consumers must not write status masks as if they were clear masks.
- Some fields have active-low or disable semantics encoded in names such as `*_DIS`, `*_BYPASS_EN`, `*_MASK_DIS`, and `*_IGNORE_*`; direct value interpretation requires preserving those names with the numeric masks.
- Clock and power controls in SYSHUB, BACO, VDDGFX, and GDC blocks are high-risk hardware state. Incorrect masks can affect power transitions, reset behavior, or fabric access.

## Unresolved Cross-Chunk References

- The `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN__SHIFT` definition and the surrounding downport PCIe register block are before line 117412.
- The include guard and file-level license/header context are before this chunk; this chunk only contains the closing `#endif`.
- Field-level consumers are outside this chunk. To determine exact runtime call sites, inspect the AMDGPU NBIO 7.0 implementation files and register helper macros that include this generated header.
- Absolute MMIO register addresses cannot be resolved from this chunk alone; the corresponding NBIO 7.0 offset/header definitions are required.
- Generated-source provenance is not visible here, so hardware reasons for reserved fields, repeated NIC400 instances, and SOCCLK versus SHUBCLK topology must be confirmed from the register database or neighboring generated headers if needed.
