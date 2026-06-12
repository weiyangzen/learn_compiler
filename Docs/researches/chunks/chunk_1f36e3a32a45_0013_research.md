# Chunk Research: chunk_1f36e3a32a45_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 30073-32598

## Scope

This chunk is a late slice of the generated NBIF 6.3.1 shift/mask header. It defines C preprocessor constants for NBIF/RCC hardware register bitfields, using the generated forms:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The range is data-only header content. It contains no functions, structs, enums, conditionals, loops, or executable statements. The visible content has 2,071 `#define` lines: 1,041 shift macros and 1,030 mask macros. The mismatch is caused by the requested range ending inside the `VF23_GPU_HDP_FLUSH_DONE` register group.

The chunk covers the tail of virtual function 15, complete repeated blocks for virtual functions 16 through 22, and the beginning of virtual function 23. The visible address-block comments include `nbif_bif_bx_dev0_epf0_vf*_BIFPFVFDEC1`, `nbif_bif_bx_dev0_epf0_vf*_SYSPFVFDEC`, `nbif_rcc_dev0_epf0_vf*_BIFPFVFDEC1`, and `nbif_rcc_dev0_epf0_vf*_BIFDEC2` for the covered VF instances, with VF15 and VF23 truncated by the chunk boundaries.

## APIs And Data Defined

The public API surface is the macro namespace consumed by AMDGPU/NBIO register access code. Each macro supplies either a bit offset or bit mask for packing, extracting, or updating fields in NBIF/RCC MMIO registers.

Visible `BIF_BX_DEV0_EPF0_VF15` content starts mid-instance and includes:

- `MAILBOX_CONTROL` handshaking fields: `TRN_MSG_VALID`, `TRN_MSG_ACK`, `RCV_MSG_VALID`, and `RCV_MSG_ACK`.
- `MAILBOX_INT_CNTL` interrupt enables for valid and ack events.
- `BIF_VMHV_MAILBOX` fields for VM/HV transmit and receive data, valid/ack bits, and transmit-ack/receive-valid interrupt enables.
- `SYSPFVFDEC` indirect MMIO access helpers: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- RCC SR-IOV/error/configuration fields and MSI-X vector table fields under `RCC_DEV0_EPF0_VF15_*`.

For each complete VF16 through VF22 block, the BIF-side definitions include:

- Bus-master/atomic status registers: `BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG`, including clear bits for logged atomic errors.
- Doorbell select-ring GPA aperture registers: high/low base and control fields for enable, mode, and size.
- HDP coherency flush controls: `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE`.
- Transaction pending state via `BIF_TRANS_PENDING`.
- Four transmit and four receive mailbox message-buffer dwords, each exposing a full-width `MSGBUF_DATA` field.
- Mailbox control, mailbox interrupt control, and VM/HV mailbox fields.
- `SYSPFVFDEC` MMIO index/data fields: `MM_OFFSET`, `MM_APER`, `MM_DATA`, and `MM_OFFSET_HI`.

For each complete VF16 through VF22 block, the RCC-side definitions include:

- `RCC_ERR_LOG` status bits for invalid SR-IOV register access and doorbell read access.
- `RCC_DOORBELL_APER_EN` doorbell aperture enable.
- `RCC_CONFIG_MEMSIZE` and `RCC_CONFIG_RESERVED` full-register fields.
- `RCC_IOV_FUNC_IDENTIFIER` fields for function identity and IOV enable.
- Four MSI-X vectors, each with `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` fields.
- `GFXMSIX_PBA` pending-bit fields for the visible MSI-X pending array.

The VF23 content begins a new `BIFPFVFDEC1` block and includes `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`, doorbell aperture base/control fields, HDP coherency flush controls, complete `GPU_HDP_FLUSH_REQ` masks/shifts, and only the first shift macros of `GPU_HDP_FLUSH_DONE` through `SDMA0`.

## Control Flow

There is no runtime control flow in this chunk. The constants affect control flow only indirectly through consumers that include the header and use token-pasted shift/mask names while reading or writing MMIO registers.

Typical consuming flow is:

1. `nbif_6_3_1_sh_mask.h` is included with the matching offset header.
2. Register helper macros paste register and field names into the `__SHIFT` and `_MASK` symbols defined here.
3. Driver code uses the shift/mask pairs to encode field values before writes, or to isolate and shift field values after reads.
4. Higher-level NBIO/SR-IOV, doorbell, HDP flush, mailbox, and MSI-X logic observes hardware status or programs hardware state through those computed MMIO values.

Because these are compile-time constants, a bad value usually does not alter local C control-flow structure. Instead, it causes later hardware programming or status reads to act on the wrong bit positions.

## State And Data Effects

This chunk has no mutable software state and performs no direct I/O. Its constants describe mutable hardware state outside the C header.

The described hardware state includes:

- Per-VF bus-master-enable and atomic error status, including write-clear style fields named `CLEAR_*`.
- Per-VF doorbell aperture enable, mode, size, and base-address fields.
- Per-VF HDP coherency flush request/done bits for `CP0` through `CP9`, `SDMA0`, `SDMA1`, and reserved engine bits 0 through 19.
- Per-VF master/slave transaction pending status.
- Per-VF mailbox payload buffers, valid/ack handshakes, interrupt enables, and VM/HV mailbox data/control bits.
- Per-VF indirect MMIO index/data access state through `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- RCC-side SR-IOV error status, doorbell aperture enable, configuration memory size/reserved registers, IOV function identifier, MSI-X vector address/data/control fields, and MSI-X pending bits.

The repeated VF16-VF22 macro blocks are intentionally instance-specific even though their field layouts are identical. The instance prefix determines which virtual function's hardware state a consumer targets.

## Dependencies

- Direct known include user for this shift/mask header:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c`
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`, supplies register addresses/base indices paired with these bitfield layouts. It is included by both `amdgpu/nbif_v6_3_1.c` and `display/dc/resource/dcn401/dcn401_resource.c`.
- Consumers generally rely on exact generated symbol spelling. Register helper macros in AMDGPU/NBIO code combine offset macros, shift macros, and mask macros to perform `RREG32`/`WREG32` style MMIO access.
- The hardware register database or generator that produced this file is not present in the chunk. The generated naming, field widths, and repeated VF instance layout are therefore external contracts.

## Risks And Invariants

- Shift and mask pairs must stay aligned. A field definition is valid only when both macros describe the same bit range.
- Exact names are ABI-like within the driver source. Renaming or re-prefixing symbols such as `BIF_BX_DEV0_EPF0_VF20_GPU_HDP_FLUSH_REQ__SDMA0_MASK` can break token-pasting users or silently bind the wrong virtual function.
- Repeated VF blocks are easy to copy incorrectly. A wrong VF number in an otherwise valid macro name can compile but target the wrong virtual function's doorbell, mailbox, HDP flush, or MSI-X state.
- Full-register masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` require width-safe unsigned operations in consumers.
- Status, clear, ack, pending, and interrupt-enable fields are behaviorally sensitive. Misprogramming fields named `CLEAR_*`, `*_ACK`, `*_PENDING`, `*_VALID`, or `*_INT_EN` can lose hardware events, fail to clear error state, or leave mailbox handshakes stuck.
- MSI-X vector fields split low address, high address, data, and control state. Incorrect masks can misroute interrupts or leave vectors masked/unmasked incorrectly.
- The file is generated; manual formatting or local edits in one instance block can obscure whether the repeated VF blocks still match the hardware source data.

## Unresolved Cross-Chunk References

- Lines before 30073 contain earlier `VF15_BIFPFVFDEC1` fields, including BME/atomic, doorbell, HDP flush, transaction pending, and mailbox message-buffer definitions. This chunk begins at `VF15_MAILBOX_CONTROL`, so VF15 is not complete here.
- The address-block comment for the VF15 `BIFPFVFDEC1` section is outside this chunk; only later VF15 register comments and following address-block comments are visible.
- Lines after 32598 contain the rest of `BIF_BX_DEV0_EPF0_VF23_GPU_HDP_FLUSH_DONE`, including remaining shift macros and all masks for that register, plus later VF23 mailbox, SYSPFVFDEC, and RCC sections.
- Earlier and later chunks are required to confirm the complete VF15 and VF23 generated patterns and to compare them against the complete VF16-VF22 pattern in this range.
- The matching offset header is required to map these shift/mask constants to absolute MMIO register offsets; this chunk only describes bit layout.
