# Chunk Research: chunk_2ec30f793fb9_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`  
Line range: 81023-83647

## Scope And Role

This chunk is a generated AMDGPU NBIO 2.3 register shift/mask header section. It exports C preprocessor constants only; there are no functions, structs, enums, inline helpers, branches, loops, or runtime side effects in the chunk.

The visible macro API describes SR-IOV virtual-function register fields for `DEV0_EPF0` VFs. The range starts at the final mask for `BIF_BX_DEV0_EPF0_VF6_HDP_MEM_COHERENCY_FLUSH_CNTL`, covers the rest of VF6 visible in this slice, covers complete repeated VF7 through VF15 groups, and ends after the two shift definitions for `BIF_BX_DEV0_EPF0_VF16_MAILBOX_INT_CNTL`. It contains 2021 `#define` lines.

## APIs And Visible Entry Points

The exported names follow the generated AMD register convention:

- `*_REGNAME__FIELD__SHIFT`: field bit position inside the hardware register.
- `*_REGNAME__FIELD_MASK`: field bit mask for read/modify/write or decode operations.
- Comment markers such as `//BIF_BX_DEV0_EPF0_VF9_GPU_HDP_FLUSH_REQ` identify the register whose fields follow.
- `// addressBlock:` comments identify generated address-space groupings. This chunk includes `SYSPFVFDEC`, `RCC ... BIFPFVFDEC1`, `BIF_BX ... BIFPFVFDEC1`, and `RCC ... BIFDEC2` blocks.

Major visible register families:

- `BIF_BX_DEV0_EPF0_VF*_MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` for indirect MMIO offset/data windows. The index has `MM_OFFSET` bits and an `MM_APER` high bit; data and high-offset registers expose full-width fields.
- `RCC_DEV0_EPF0_VF*_RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER` for RCC-side VF error/status, doorbell aperture enable, memory sizing/configuration, and IOV identity fields.
- `BIF_BX_DEV0_EPF0_VF*_BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG` for bus-master-enable and unsupported-request atomic error status plus clear bits.
- `BIF_BX_DEV0_EPF0_VF*_DOORBELL_SELFRING_GPA_APER_BASE_HIGH/LOW/CNTL` for self-ring GPA doorbell aperture base, enable, mode, and size fields.
- `BIF_BX_DEV0_EPF0_VF*_HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE` for HDP register/memory coherency flush address bits and per-engine flush request/done bits.
- `BIF_BX_DEV0_EPF0_VF*_BIF_TRANS_PENDING` and `NBIF_GFX_ADDR_LUT_BYPASS` for master/slave transaction-pending status and address LUT bypass control.
- `BIF_BX_DEV0_EPF0_VF*_MAILBOX_MSGBUF_TRN_DW0..DW3`, `MAILBOX_MSGBUF_RCV_DW0..DW3`, `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, and `BIF_VMHV_MAILBOX` for transmit/receive mailbox payloads, valid/ack handshakes, interrupt enables, and compact VM/HV mailbox data/status bits.
- `RCC_DEV0_EPF0_VF*_GFXMSIX_VECT0..VECT3_ADDR_LO/HI/MSG_DATA/CONTROL` and `GFXMSIX_PBA` for four MSI-X vectors per VF, including message address/data, per-vector mask bit, and pending bits.

## Control Flow

There is no executable control flow in this chunk. The file is declarative hardware metadata.

The structural flow is generated and repetitive:

1. Complete the VF6 `BIFPFVFDEC1` tail, beginning with an already-started HDP memory coherency flush control register and continuing through HDP flush request/done, transaction pending, LUT bypass, mailbox buffers/control, mailbox interrupts, and VM/HV mailbox fields.
2. Define VF6 `RCC ... BIFDEC2` MSI-X vector and pending-bit fields.
3. For each complete VF7 through VF15 block, define `SYSPFVFDEC` indirect MMIO fields, RCC `BIFPFVFDEC1` error/config/IOV fields, BIF `BIFPFVFDEC1` BME/atomic/doorbell/HDP/mailbox fields, and RCC `BIFDEC2` MSI-X fields.
4. Start VF16 with `SYSPFVFDEC`, RCC `BIFPFVFDEC1`, and BIF `BIFPFVFDEC1` fields through the first two `MAILBOX_INT_CNTL` shifts. The matching `MAILBOX_INT_CNTL` masks and subsequent VF16 VM/HV mailbox and MSI-X fields are outside this chunk.

Downstream driver control flow is expected to come from AMDGPU register access code that includes this header with companion offset headers, shifts values by `__SHIFT`, masks them with `_MASK`, and uses register read/modify/write helpers.

## State And Data

All state described here is hardware register state encoded as bitfields. The constants do not store runtime state in memory.

Important state categories:

- Indirect MMIO window state: `MM_INDEX` selects low offset bits and aperture, `MM_INDEX_HI` carries high offset bits, and `MM_DATA` carries the 32-bit data payload. These appear for VF7 through VF16; VF6's corresponding start is outside this range.
- RCC VF status/configuration: invalid SR-IOV register access status, doorbell read-access status, doorbell aperture enable, memory-size/config-reserved words, function identifier, and `IOV_ENABLE`.
- BIF error and clear state: `BIF_BME_STATUS` reports `DMA_ON_BME_LOW` and provides `CLEAR_DMA_ON_BME_LOW`; `BIF_ATOMIC_ERR_LOG` reports unsupported atomic opcode, request-enable-low, length, and non-relaxed issues with separate clear bits at the upper halfword.
- Doorbell aperture state: self-ring GPA base is split into high and low full-width registers, while control provides enable at bit 0, mode at bit 1, and size in bits covered by `0x000FFF00L`.
- HDP coherency state: register and memory coherency flush controls each expose a flush-address bit, while GPU HDP flush request/done registers expose CP0 through CP9 plus SDMA0 and SDMA1 bits.
- Transaction and address translation state: `BIF_TRANS_PENDING` has separate master and slave pending bits; `NBIF_GFX_ADDR_LUT_BYPASS` has a single bypass bit.
- Mailbox state: transmit and receive message buffers are four 32-bit data words each; `MAILBOX_CONTROL` uses transmit valid/ack bits at 0/1 and receive valid/ack bits at 8/9; `MAILBOX_INT_CNTL` enables valid and ack interrupts; `BIF_VMHV_MAILBOX` packs interrupt enables, 4-bit transmit/receive data fields, valid bits, and ack bits.
- MSI-X state: each VF has four GFX MSI-X vectors with 32-bit high address, aligned low address (`MSG_ADDR_LO` starts at bit 2 and masks `0xFFFFFFFCL`), 32-bit message data, and a single mask bit. `GFXMSIX_PBA` exposes four pending bits.

Most masks use 32-bit-looking `L`-suffixed literals. Full-register data fields use `0xFFFFFFFFL`; single-bit fields use one-hot masks; multi-bit fields such as mailbox data and doorbell aperture size use narrower contiguous masks.

## Dependencies

This chunk depends on the generated AMDGPU NBIO ASIC register include ecosystem:

- Companion NBIO 2.3 offset/address headers provide the register addresses. This `_sh_mask.h` file only provides field positions and masks.
- Earlier and later parts of `nbio_2_3_sh_mask.h` provide adjacent generated field definitions for the same VF families and for VFs not complete in this range.
- Downstream code depends on exact macro spelling, including `BIF_BX_DEV0_EPF0_VF*` versus `RCC_DEV0_EPF0_VF*` prefixes and `TRN`, `RCV`, `VMHV`, `GFXMSIX`, and `SELFRING_GPA` names.
- Register access helpers elsewhere in the AMDGPU driver combine these macros with address macros and hardware read/write operations.
- The repeated VF layout is a generated contract: VF7 through VF15 have parallel field names and bit layouts in this chunk, while VF6 and VF16 are only partial because of chunk boundaries.

## Risks And Edge Cases

- The chunk starts mid-register. Line 81023 contains only the `HDP_MEM_FLUSH_ADDR_MASK` for VF6; the matching comment and `__SHIFT` are immediately before this range.
- The chunk ends mid-register. Line 83647 contains `BIF_BX_DEV0_EPF0_VF16_MAILBOX_INT_CNTL__ACK_INT_EN__SHIFT`; the corresponding `VALID_INT_EN_MASK`, `ACK_INT_EN_MASK`, VF16 `BIF_VMHV_MAILBOX`, and subsequent VF16 MSI-X definitions continue after this range.
- VF6 is incomplete in this chunk: its `SYSPFVFDEC`, RCC `BIFPFVFDEC1`, early BIF `BIFPFVFDEC1`, and part of HDP coherency fields are defined before line 81023.
- VF16 is incomplete in this chunk: only `SYSPFVFDEC`, RCC `BIFPFVFDEC1`, and BIF `BIFPFVFDEC1` through the first two mailbox interrupt shifts are visible.
- The repeated VF7-VF15 blocks are easy to copy incorrectly. A macro for the wrong VF number or wrong `RCC`/`BIF_BX` prefix can compile while addressing or decoding a different VF register field.
- Status/clear registers mix low status bits with high clear bits, especially `BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG`. Write paths must avoid treating the clear masks as ordinary status values.
- Mailbox valid/ack handshakes are split between transmit and receive directions. Confusing `TRN_MSG_ACK` with `RCV_MSG_ACK`, or enabling interrupts without clearing stale state, can produce incorrect mailbox behavior at the driver level.
- MSI-X low-address masks require alignment because `MSG_ADDR_LO` starts at bit 2. Code that writes unaligned message addresses would lose low bits under the mask.
- The header exposes raw hardware contracts without semantic validation. Invalid doorbell aperture sizes, LUT bypass settings, or HDP flush sequencing errors would not be caught by the preprocessor.

## Unresolved Cross-Chunk References

- Lines before 81023 are needed to complete VF6, including the start of `BIF_BX_DEV0_EPF0_VF6_HDP_MEM_COHERENCY_FLUSH_CNTL` and the preceding VF6 MMIO/RCC/BIF definitions.
- Lines after 83647 are needed to complete `BIF_BX_DEV0_EPF0_VF16_MAILBOX_INT_CNTL` masks and the rest of VF16 mailbox/MSI-X definitions.
- Companion generated address headers are required to map these field masks to actual register offsets.
- Driver call sites that use these macros are outside this chunk, so the actual programming sequences for HDP flushes, mailbox handshakes, doorbell aperture setup, and MSI-X programming remain unresolved here.
- Neighboring chunks are needed to confirm whether the same pattern continues for later VFs and to compare any non-repeated fields outside VF7-VF15.
