# Chunk Research: chunk_cb919714744f_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 32599-32806

## Scope

This chunk is the final section of the generated NBIF 6.3.1 shift/mask header. It contains preprocessor constants for bit positions and masks for VF23 BIF/RCC registers, then closes the `_nbif_6_3_1_SH_MASK_HEADER` include guard with `#endif`.

There are no C functions, structs, enums, storage objects, inline helpers, runtime branches, or executable statements in this range. The API surface is entirely `#define` constants grouped by register comment markers.

The chunk starts in the middle of `BIF_BX_DEV0_EPF0_VF23_GPU_HDP_FLUSH_DONE`: the register comment and earlier `CP0` through `SDMA0` shift constants are before line 32599. From there it covers transaction-pending status, VF mailbox buffers and handshakes, indirect MM index/data access registers, RCC VF error/config registers, four GFX MSI-X vector entries, the MSI-X pending-bit array, and the header terminator.

## APIs And Data Defined

The visible macro pattern is:

- `BIF_BX_DEV0_EPF0_VF23_<REGISTER>__<FIELD>__SHIFT`: field bit offset for a BIF VF23 register.
- `BIF_BX_DEV0_EPF0_VF23_<REGISTER>__<FIELD>_MASK`: field mask for the same BIF VF23 register field.
- `RCC_DEV0_EPF0_VF23_<REGISTER>__<FIELD>__SHIFT`: field bit offset for an RCC VF23 register.
- `RCC_DEV0_EPF0_VF23_<REGISTER>__<FIELD>_MASK`: field mask for the same RCC VF23 register field.

Register groups visible in this chunk:

- `BIF_BX_DEV0_EPF0_VF23_GPU_HDP_FLUSH_DONE`: completion bits for HDP flush engines. Visible lines include the `SDMA1` shift, reserved engine shifts 0-19, and masks for `CP0` through `CP9`, `SDMA0`, `SDMA1`, and reserved engines 0-19.
- `BIF_BX_DEV0_EPF0_VF23_BIF_TRANS_PENDING`: two single-bit status fields for master and slave BIF transaction-pending state.
- `BIF_BX_DEV0_EPF0_VF23_MAILBOX_MSGBUF_TRN_DW0` through `DW3`: four 32-bit transmit message-buffer data words.
- `BIF_BX_DEV0_EPF0_VF23_MAILBOX_MSGBUF_RCV_DW0` through `DW3`: four 32-bit receive message-buffer data words.
- `BIF_BX_DEV0_EPF0_VF23_MAILBOX_CONTROL`: transmit-valid, transmit-ack, receive-valid, and receive-ack handshake bits at bit positions 0, 1, 8, and 9.
- `BIF_BX_DEV0_EPF0_VF23_MAILBOX_INT_CNTL`: interrupt-enable bits for mailbox valid and ack events.
- `BIF_BX_DEV0_EPF0_VF23_BIF_VMHV_MAILBOX`: compact VM/HV mailbox control with transmit/receive interrupt enables, 4-bit transmit and receive message data fields, valid bits, and ack bits.
- `BIF_BX_DEV0_EPF0_VF23_MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`: indirect MMIO index/data fields, including low 31-bit offset, high 32-bit offset, full 32-bit data, and the high-bit aperture selector.
- `RCC_DEV0_EPF0_VF23_RCC_ERR_LOG`: invalid SR-IOV register access and doorbell read access status bits.
- `RCC_DEV0_EPF0_VF23_RCC_DOORBELL_APER_EN`: single-bit doorbell aperture enable.
- `RCC_DEV0_EPF0_VF23_RCC_CONFIG_MEMSIZE` and `RCC_CONFIG_RESERVED`: full-width 32-bit configuration fields.
- `RCC_DEV0_EPF0_VF23_RCC_IOV_FUNC_IDENTIFIER`: function identifier at bit 0 and IOV enable at bit 31.
- `RCC_DEV0_EPF0_VF23_GFXMSIX_VECT0` through `VECT3`: MSI-X vector table fields for low address bits 31:2, high address, message data, and the per-vector mask bit.
- `RCC_DEV0_EPF0_VF23_GFXMSIX_PBA`: pending-bit array fields for pending bits 0 and 1.

Within the requested range there are 159 `#define` lines: 74 shift constants and 89 mask constants. The count is intentionally unbalanced because the first register is split across the chunk boundary; earlier shift constants for the `GPU_HDP_FLUSH_DONE` fields are outside this range.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor also has no conditional logic inside the requested range beyond the final unconditional `#endif` that terminates the file-level include guard opened earlier in the header.

The only meaningful ordering is generated register-map order:

1. Finish the `GPU_HDP_FLUSH_DONE` field layout started before this chunk.
2. Define VF23 BIF transaction status and mailbox data/control fields.
3. Switch to the `nbif_bif_bx_dev0_epf0_vf23_SYSPFVFDEC` address block and define indirect MM index/data field layouts.
4. Switch to the `nbif_rcc_dev0_epf0_vf23_BIFPFVFDEC1` address block and define RCC error, doorbell, memory-size, reserved, and IOV identifier field layouts.
5. Switch to the `nbif_rcc_dev0_epf0_vf23_BIFDEC2` address block and define MSI-X vector table and PBA field layouts.
6. Close the header guard.

Runtime sequencing such as polling flush completion, checking transaction-pending status, acknowledging mailbox messages, programming MSI-X entries, or preserving reserved bits is implemented by consumers that combine these macros with register offsets and MMIO helpers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers, allocate memory, mutate driver state, take locks, or emit code by itself.

The constants indirectly describe hardware state that consumers may access:

- HDP flush completion state per command processor engine, SDMA engine, and reserved engine slot.
- BIF master/slave outstanding-transaction status.
- VF transmit and receive mailbox payload words and valid/ack handshakes.
- VM/HV mailbox interrupt-enable, message-data, valid, and ack state.
- Indirect MMIO index/data selection state for the VF23 system PF/VF decode block.
- RCC SR-IOV invalid-access and doorbell-read error status.
- Doorbell aperture enablement and reported/configured memory-size fields.
- VF identity/IOV-enable reporting.
- MSI-X vector address, message data, vector mask, and pending bits for the VF23 GFX MSI-X table.

Wrong values here would normally compile cleanly but can cause hardware-visible misprogramming: polling the wrong completion bit, failing to detect pending BIF traffic, corrupting mailbox handshakes, enabling or disabling the wrong interrupt path, or writing an incorrectly aligned MSI-X message address.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h` supplies the matching register offsets and base indices. The matching offsets show these BIF VF23 mailbox/status registers at base index 2, the `MM_INDEX`/`MM_DATA` indirect registers at base index 0, and the RCC GFX MSI-X table/PBA registers at base index 3.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` includes both `nbif_6_3_1_offset.h` and this shift/mask header. That C file uses the generated register macros through AMDGPU register access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15_PREREG`, and `REG_SET_FIELD`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` includes `nbif_6_3_1_offset.h` for DCN 4.0.1 resource register address construction; it does not include this shift/mask header in the visible include list.
- AMDGPU register helper macros depend on the naming convention that pairs `reg<REGISTER>` offset macros with `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` field macros.
- The sibling generated header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h` contains closely matching VF23 BIF/mailbox/MSI-X field definitions. One visible difference is that its `RCC_DEV0_EPF0_VF23_GFXMSIX_PBA` has pending bits 0-3, while this NBIF 6.3.1 chunk exposes only pending bits 0-1.
- Hardware register metadata or the generator that produced this header is an external dependency. This chunk records bit positions and masks but not reset values, read/write permissions, write-one-to-clear behavior, volatility, timing requirements, or legal value ranges beyond mask width.

## Risks And Invariants

- Boundary risk: `BIF_BX_DEV0_EPF0_VF23_GPU_HDP_FLUSH_DONE` starts before line 32599. A per-chunk audit that expects every field to have both visible shift and mask definitions will incorrectly flag this register unless it reads the previous chunk.
- The `GPU_HDP_FLUSH_DONE` field layout is a dense 32-bit bitmap. The visible masks imply `CP0` through `CP9` occupy bits 0-9, `SDMA0` and `SDMA1` occupy bits 10-11, and reserved engines 0-19 occupy bits 12-31. Consumers must keep this aligned with the preceding `GPU_HDP_FLUSH_REQ` layout.
- Mailbox data words are full 32-bit fields, but the mailbox control and interrupt registers use sparse single-bit handshakes. Accidentally using a data mask on a control register, or mixing transmit and receive ack/valid bits, would produce silent protocol failures.
- `BIF_VMHV_MAILBOX` has multi-bit message-data fields at bits 8-11 and 16-19 plus one-bit valid/ack flags. Callers must shift and mask the 4-bit payload values before composing register writes.
- `MM_INDEX` splits the indirect offset and aperture selector into `MM_OFFSET_MASK` and `MM_APER_MASK`; overwriting bit 31 while updating the offset can redirect accesses to the wrong aperture.
- `RCC_CONFIG_MEMSIZE` and `RCC_CONFIG_RESERVED` are full-width masks. Full-register writes through these macros would need hardware-specific access permission knowledge that is not represented in this header.
- MSI-X low address fields intentionally mask off bits 1:0 (`MSG_ADDR_LO_MASK` is `0xFFFFFFFC` and shift is 2). Consumers must preserve PCI/MSI-X address alignment and must combine low and high address fields correctly.
- MSI-X vector entries 0-3 repeat the same field layout. Copy/paste or generated-name errors can target the wrong vector index while still compiling.
- The NBIF 6.3.1 PBA exposes only `MSIX_PENDING_BITS_0` and `MSIX_PENDING_BITS_1` in this chunk. Consumers or cross-family code assuming four pending bits, as seen in the sibling NBIO 2.3 header, may read nonexistent fields for this ASIC register map.
- The final `#endif` closes the entire header guard. Any chunk-level extraction or generated merge must preserve the earlier opening guard and must not add extra trailing declarations after the guard close.

## Unresolved Cross-Chunk References

- The `BIF_BX_DEV0_EPF0_VF23_GPU_HDP_FLUSH_DONE` comment and the shifts for `CP0` through `SDMA0` are before line 32599.
- The corresponding `BIF_BX_DEV0_EPF0_VF23_GPU_HDP_FLUSH_REQ`, HDP coherency flush control, doorbell self-ring aperture, BIF BME status, and atomic error definitions are in the previous chunk region.
- The file-level license, include guard opening, and all earlier NBIF/RCC/VF register families are outside this requested range.
- Register addresses, base indices, and address-block base information are in `nbif_6_3_1_offset.h`, not in this shift/mask chunk.
- Actual consumers that poll HDP flush done, service VF mailboxes, handle RCC SR-IOV errors, or program MSI-X vectors are not defined here. This chunk only provides the field constants they would use.
- Hardware semantics for sticky status, clear behavior, write protection, reset defaults, and required ordering are not encoded in these macros.
