# Chunk Research: chunk_48a7a15f228f_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 27563-30072

## Scope

This chunk is a middle slice of a generated AMD NBIF 6.3.1 shift/mask header. It contains C preprocessor constants for register bitfield positions and masks, focused on SR-IOV virtual-function register blocks under `BIF_BX_DEV0_EPF0_VF*` and `RCC_DEV0_EPF0_VF*`.

The range is data-only header content. It defines no functions, structs, enums, inline helpers, or executable statements. It starts inside the `VF8_BIF_ATOMIC_ERR_LOG` mask list and ends inside the `VF15` mailbox message-buffer receive definitions, before `VF15_MAILBOX_CONTROL`.

Visible coverage:

- Tail of the VF8 BIF/RCC block, beginning with two `BIF_ATOMIC_ERR_LOG` clear masks and then covering VF8 doorbell, HDP flush, mailbox, MM index/data, RCC config, and GFX MSI-X fields.
- Complete repeated blocks for VF9 through VF14.
- Beginning of the VF15 BIF block through `MAILBOX_MSGBUF_RCV_DW3`.

The chunk contains 2,072 `#define` lines and 382 comment/address-block lines. The visible virtual-function identifiers are VF8 through VF15.

## APIs And Data Defined

The API surface is a set of public preprocessor macros consumed by AMDGPU NBIF code and generated register helpers. Each register field generally has paired symbols:

- `<REGISTER>__<FIELD>__SHIFT`, holding the bit position.
- `<REGISTER>__<FIELD>_MASK`, holding the bit mask as a 32-bit hex literal with an `L` suffix.

Major BIF field families visible in this chunk:

- `BIF_BME_STATUS`: exposes `DMA_ON_BME_LOW` and its clear bit for complete VF9-VF15 blocks; VF8's opening fields are in the previous chunk.
- `BIF_ATOMIC_ERR_LOG`: exposes unsupported-request atomic error status bits for opcode, request-enable low, length, and non-relaxed ordering, plus clear bits at positions `0x10` through `0x13`.
- `DOORBELL_SELFRING_GPA_APER_BASE_HIGH/LOW` and `DOORBELL_SELFRING_GPA_APER_CNTL`: define the self-ring doorbell GPA aperture base and control fields, including enable, mode, and size.
- `HDP_*_COHERENCY_*_CNTL`: define single-bit flush/invalidate request fields for register and memory coherency.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE`: define a 32-bit engine bitmap with CP0-CP9, SDMA0-SDMA1, and reserved engine bits RSVD_ENG0-RSVD_ENG19.
- `BIF_TRANS_PENDING`: defines master and slave transaction-pending status bits.
- `MAILBOX_MSGBUF_TRN_DW0..DW3` and `MAILBOX_MSGBUF_RCV_DW0..DW3`: define full-width `MSGBUF_DATA` fields for transmit and receive message-buffer doublewords.
- `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, and `BIF_VMHV_MAILBOX`: visible for VF8-VF14, defining valid/ack handshakes, interrupt enables, and compact VM/HV mailbox data/status fields. VF15 versions continue after this chunk.
- `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`: visible for VF8-VF14, defining indexed MMIO access offset, aperture select, data, and high offset fields.

Major RCC field families visible in this chunk:

- `RCC_ERR_LOG`: invalid register access and doorbell read-access status bits.
- `RCC_DOORBELL_APER_EN`: doorbell aperture enable bit.
- `RCC_CONFIG_MEMSIZE` and `RCC_CONFIG_RESERVED`: full-width configuration fields.
- `RCC_IOV_FUNC_IDENTIFIER`: function identifier bit and high `IOV_ENABLE` bit.
- `GFXMSIX_VECT0..VECT3_ADDR_LO/HI`, `MSG_DATA`, and `CONTROL`: MSI-X vector address, data, and mask-bit fields.
- `GFXMSIX_PBA`: pending-bit array fields. In this NBIF 6.3.1 chunk, each visible PBA block exposes pending bits 0 and 1.

## Control Flow

There is no runtime control flow in this chunk. The only operation performed by the source text is macro substitution during preprocessing.

The implied consuming flow is:

1. A C source such as `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` includes `nbif_6_3_1_offset.h` and this matching `nbif_6_3_1_sh_mask.h`.
2. Driver code names a register offset macro from the offset header, then uses matching `__SHIFT` and `_MASK` symbols from this header through helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15_PREREG`, `RREG32_SOC15`, or `WREG32_SOC15`.
3. The helper masks and shifts values into or out of MMIO register words.

Although this chunk has no branches, bad data here can affect later control decisions in consumers. For example, incorrect pending, valid, ack, flush-done, MSI-X mask, or SR-IOV status masks could make driver code believe a hardware event is complete, pending, enabled, or disabled when the hardware register says otherwise.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware access. Its constants describe hardware state layout for NBIF virtual-function registers.

State described by this chunk includes:

- Virtual-function bus-master-enable status and clear bits.
- Atomic operation unsupported-request error logging and clear bits.
- Per-VF self-ring doorbell aperture base, enable, mode, and size.
- HDP register/memory coherency flush and invalidate request/done state.
- GPU HDP flush request and completion bitmaps across CP, SDMA, and reserved engines.
- BIF master/slave transaction-pending flags.
- Per-VF mailbox transmit and receive payloads, valid/ack handshake bits, interrupt controls, and VM/HV compact mailbox fields.
- Indexed MMIO access state via MM index, data, and high-index registers.
- RCC SR-IOV access error status, doorbell aperture enablement, configured memory size, IOV function identity, and MSI-X vector/PBA state.

The repeated VF layout is itself an invariant: VF9 through VF14 expose the same field structure, and VF8/VF15 are partial only because this chunk begins and ends mid-block.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` includes this header directly, together with `nbif_6_3_1_offset.h`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`, supplies `reg...` register addresses and `*_BASE_IDX` values for the same register names. This chunk supplies only field layout, not register addresses.
- AMDGPU register helpers from the broader driver, including SOC15 read/write and field helper macros, depend on exact naming conventions: register-token plus field-token must match the generated macro names here.
- Similar generated NBIO/NBIF headers define neighboring ASIC revisions and related blocks. They are useful for comparison but are not interchangeable contracts for NBIF 6.3.1.
- Hardware semantics are external to the header. This file encodes generated register database facts, while actual behavior depends on the NBIF/RCC hardware implementation and the driver code that reads or writes these fields.

## Risks And Invariants

- Exact numeric fidelity is critical. A wrong shift or mask can silently corrupt MMIO field extraction or update operations.
- Name fidelity is also critical. Consumers use token-pasting helper patterns, so renaming a macro or changing field/register spelling can break compilation even if the value is unchanged.
- Each mask must align with its corresponding shift. The chunk repeatedly pairs single-bit masks such as `0x00000001L` with shift `0x0`, full-width masks with shift `0x0`, high mailbox/status masks with shifts such as `0x17` through `0x19`, and GPU HDP engine bitmap masks with shifts `0x0` through `0x1f`.
- The VF blocks are repetitive but not safe to hand-edit by copy/paste. A wrong VF number in a macro name would compile as a distinct symbol but describe the wrong virtual-function register field.
- Some fields are operational handshakes or clear-on-write style bits, such as mailbox valid/ack fields and atomic-error clear fields. Misusing their masks can clear or acknowledge the wrong condition.
- MSI-X address low fields intentionally start at shift `0x2` with mask `0xFFFFFFFCL`, implying alignment. Treating those fields as full-width address lows would include reserved low bits.
- The chunk is not independently complete: VF8 lacks the beginning of its BIF block in this range, and VF15 lacks the later mailbox, MM, and RCC definitions here.

## Unresolved Cross-Chunk References

- Lines before 27563 contain the beginning of the VF8 block, including the `VF8_BIF_BME_STATUS` definitions and most of `VF8_BIF_ATOMIC_ERR_LOG`.
- Lines after 30072 continue the VF15 block, starting with `BIF_BX_DEV0_EPF0_VF15_MAILBOX_CONTROL` at line 30073, then mailbox interrupt, VM/HV mailbox, MM index/data, RCC config, and GFX MSI-X fields.
- The file-level include guard, license, earlier PF/VF blocks, later VF blocks, and closing `#endif` are outside this chunk.
- The offset/base-index pairing for every register must be verified against `nbif_6_3_1_offset.h`; this chunk alone cannot resolve absolute MMIO addresses.
- Runtime call sites that program VF-specific mailbox, doorbell, HDP flush, or MSI-X fields are outside this generated header and must be inspected in AMDGPU NBIF/SR-IOV code to determine which of these VF8-VF15 fields are actively used.
