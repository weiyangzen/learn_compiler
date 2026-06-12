# Chunk Research: chunk_4ccf26f7f9f1_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 83648-86286

## Scope

This chunk is a data-only section of the generated NBIO 2.3 shift/mask header. It contains C preprocessor constants for SR-IOV virtual-function NBIF/RCC register fields. There are no functions, structs, enums, include directives, conditionals, or executable statements in this range.

The requested range contains 2,015 visible `#define` lines: 1,007 `__SHIFT` macros and 1,008 `_MASK` macros. The one-extra mask is a chunk-boundary artifact: line 83648 starts with masks for `BIF_BX_DEV0_EPF0_VF16_MAILBOX_INT_CNTL`, whose shift definitions are on lines 83646-83647 outside the requested range. The range also ends mid-register at `RCC_DEV0_EPF0_VF27_RCC_CONFIG_RESERVED__CONFIG_RESERVED__SHIFT`; its matching mask and later VF27 fields continue after line 86286.

## APIs And Data Defined

The exposed API is the generated register-field macro contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted bit mask value, generally with an `L` suffix.
- Exact macro spelling is part of the compile-time interface because AMD register helper code commonly uses generated names or token-pasting conventions with the matching offset header.

The visible virtual-function coverage is:

- Partial VF16 tail: `BIF_BX_DEV0_EPF0_VF16_MAILBOX_INT_CNTL`, `BIF_BX_DEV0_EPF0_VF16_BIF_VMHV_MAILBOX`, and the complete VF16 RCC GFX MSI-X vector/PBA block.
- Complete VF17 through VF26 repeated blocks: `SYSPFVFDEC`, RCC `BIFPFVFDEC1`, BIF `BIFPFVFDEC1`, and RCC `BIFDEC2`.
- Partial VF27 head: `SYSPFVFDEC` and the opening RCC `BIFPFVFDEC1` fields through the shift for `RCC_CONFIG_RESERVED`.

For each complete VF17-VF26 instance, the chunk defines the same register-field families:

- System PF/VF MMIO indexing: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` fields for indirect MMIO offset/data access.
- RCC status/configuration: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER`.
- BIF status and error logging: BME-low status/clear bits and unsupported atomic request error bits plus clear bits.
- Doorbell self-ring GPA aperture fields: base high/low, enable, mode, and size.
- HDP coherency and flush state: register/memory flush controls plus `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` bits for `CP0`-`CP9` and `SDMA0`-`SDMA1`.
- Transaction and address-routing status: master/slave transaction pending bits and `NBIF_GFX_ADDR_LUT_BYPASS`.
- VF mailbox registers: four transmit dwords, four receive dwords, mailbox valid/ack control bits, mailbox interrupt enable bits, and compact VM/HV mailbox data/valid/ack/interrupt fields.
- MSI-X table/PBA fields: four GFX MSI-X vectors, each with address low/high, message data, and mask bit, plus pending bits 0-3 in `GFXMSIX_PBA`.

## Control Flow

There is no direct runtime control flow in this chunk. These macros become operands for runtime register access paths elsewhere in the AMDGPU driver.

A typical consuming flow is:

1. NBIO, power-management, or virtualization code includes `nbio_2_3_sh_mask.h` together with `nbio_2_3_offset.h`.
2. Code selects a VF-specific register offset such as `BIF_BX_DEV0_EPF0_VF<n>_GPU_HDP_FLUSH_REQ` or `RCC_DEV0_EPF0_VF<n>_GFXMSIX_VECT0_CONTROL` from the offset header.
3. The corresponding `__SHIFT` and `_MASK` macros from this file are used to compose writes, update selected fields, poll status bits, or decode readback values.
4. Hardware state changes or is observed for VF MMIO access, doorbells, HDP flush completion, mailbox exchange, transaction drain status, MSI-X routing, and SR-IOV error/status reporting.

Bad constants here can therefore create behavioral faults even though the header itself contains no branches or calls. A wrong field location can make software clear the wrong error bit, poll the wrong flush-done bit, enable the wrong mailbox interrupt, mask the wrong MSI-X vector, or corrupt a VF doorbell/GPA aperture field.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes on its own.
- Consumer writes can affect per-VF indirect MMIO indexing, doorbell aperture enablement and sizing, BME-low and atomic-error clear bits, HDP flush requests, mailbox transmit/receive acknowledgment bits, VM/HV mailbox interrupt enables, and MSI-X mask bits.
- Consumer reads can observe invalid SR-IOV access status, doorbell read access status, DMA-on-BME-low status, atomic unsupported-request causes, HDP flush completion, pending BIF transactions, mailbox valid/ack state, VM/HV mailbox data, and MSI-X pending bits.
- Masks are already shifted into register position; consumers should not treat `_MASK` values as unshifted widths.
- Several registers have paired status and clear fields in the same 32-bit word, such as `BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG`. Writing clear masks without preserving other bits can alter hardware state.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` use the same bit layout for CP/SDMA engines, so request/done matching depends on preserving identical field names and bit positions across the pair.
- `MAILBOX_CONTROL` and `BIF_VMHV_MAILBOX` encode transmit and receive sides in one register. Directional naming (`TRN` versus `RCV`) is significant for software mailbox handshakes.

## Dependencies

- The matching register offsets and base-index macros live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`.
- Default/reset values for related registers are supplied by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`.
- Direct include sites visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- Runtime semantics depend on AMDGPU NBIO, SR-IOV/MxGPU, and SMU code that decides when these VF-specific registers are readable, writable, polled, or only meaningful for physical-function management.
- Hardware behavior not encoded in this header includes access permissions, write-one-to-clear behavior, reset values, ordering requirements for HDP flushes and mailbox handshakes, legal doorbell aperture sizes, and MSI-X programming rules.

## Risks And Invariants

- Generated-name fidelity is the main invariant. Renaming or normalizing repeated `VF<n>` definitions can break compile-time users or silently point code at the wrong virtual function.
- Repetition across VF17-VF26 is intentional. Hand deduplication would remove concrete generated symbols that code may reference directly.
- VF-local scope is encoded in the prefix. Mixing `BIF_BX_DEV0_EPF0_VF<n>` and `RCC_DEV0_EPF0_VF<n>` fields, or copying fields between neighboring VFs, can compile while accessing the wrong register block.
- Shift/mask pairs must stay aligned. Single-bit flags such as `BIF_DOORBELL_APER_EN`, multi-bit fields such as `DOORBELL_SELFRING_GPA_APER_SIZE`, and full-width fields such as `CONFIG_MEMSIZE` and mailbox dwords each depend on exact mask width.
- Clear bits are adjacent to status bits in error/status registers. Consumers need the wider runtime convention for whether fields are sticky, write-one-to-clear, or read-only.
- MSI-X address low masks start at bit 2 (`0xFFFFFFFC`), reflecting alignment of MSI-X message addresses. Treating this as a full 32-bit address field would lose the low-bit invariant.
- Boundary incompleteness matters for validators: the first visible two macros complete a VF16 register whose shifts are outside the range, and the final visible macro starts a VF27 field whose mask is outside the range.

## Unresolved Cross-Chunk References

- Lines before 83648 contain the beginning of the VF16 mailbox section, including the missing `BIF_BX_DEV0_EPF0_VF16_MAILBOX_INT_CNTL__VALID_INT_EN__SHIFT` and `ACK_INT_EN__SHIFT` macros and earlier VF16 mailbox message-buffer/control definitions.
- Lines after 86286 contain the rest of `RCC_DEV0_EPF0_VF27_RCC_CONFIG_RESERVED`, `RCC_DEV0_EPF0_VF27_RCC_IOV_FUNC_IDENTIFIER`, and the later VF27 BIF, mailbox, HDP, and MSI-X field definitions.
- Earlier and later chunks are needed to determine whether the VF0-VF31 family is fully regular across all VFs or whether any VF-specific exceptions exist outside VF16-VF27.
- The offset/default headers are required to connect these field masks to numeric register addresses and reset/default values.
- Runtime users outside this generated header are needed to resolve sequencing and side-effect questions for HDP flush request/done polling, mailbox valid/ack ownership, SR-IOV error clears, doorbell aperture programming, and MSI-X table updates.
