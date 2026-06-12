# Chunk Research: chunk_b79aa7540ef8_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`
Line range: 10030-11287

## Scope

This chunk is the final slice of the generated NBIF 6.3.1 register-offset header. It starts mid-address-block in the virtual-function 12 system PF/VF decode region, continues through repeated VF13-VF23 BIF/RCC register groups, and ends with the file's closing `#endif` for `_nbif_6_3_1_OFFSET_HEADER`.

The content is data-only C preprocessor API: there are no functions, structs, enums, inline helpers, conditionals, or executable statements. The chunk contains 1,071 visible `#define` lines: 535 offset/value macros and 536 `*_BASE_IDX` selector macros. The one-extra base-index macro is expected because the chunk begins at `regBIF_BX_DEV0_EPF0_VF12_MM_DATA_BASE_IDX`; its matching offset macro is in the previous chunk. There are 46 visible `addressBlock` comments.

## APIs And Data Defined

The exported API is a tail section of register name macros consumed by AMDGPU NBIF code and generated register-list machinery. Each register generally appears as a pair:

- `regBIF_BX_DEV0_EPF0_VF<n>_<REGISTER>` or `regRCC_DEV0_EPF0_VF<n>_<REGISTER>` holding the register offset.
- The matching `..._BASE_IDX` macro holding the base-address segment selector.

Visible virtual-function coverage:

- VF12: continuation of `nbif_bif_bx_dev0_epf0_vf12_SYSPFVFDEC` at `MM_DATA_BASE_IDX`, `MM_INDEX_HI`, then complete RCC blocks for `RCC_ERR_LOG`, RCC doorbell/config/function identifiers, and GFX MSI-X vectors.
- VF13-VF15: complete BIF PF/VF decode, system PF/VF decode, RCC PF/VF decode, and RCC GFX MSI-X decode groups.
- VF16-VF23: complete visible BIF PF/VF decode, system PF/VF decode, RCC PF/VF decode, and RCC GFX MSI-X decode groups, with a slightly smaller BIF PF/VF register set than VF13-VF15.

Major register families:

- BIF PF/VF status and errors: `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`.
- Doorbell aperture controls: `DOORBELL_SELFRING_GPA_APER_BASE_HIGH`, `..._LOW`, and `..._CNTL`.
- HDP coherency and flush controls: `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE`.
- VF transaction and mailbox registers: `BIF_TRANS_PENDING`, transmit and receive `MAILBOX_MSGBUF_*_DW0..DW3`, `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, and `BIF_VMHV_MAILBOX`.
- Indirect MMIO access registers in `SYSPFVFDEC`: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- RCC per-VF state: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER`.
- RCC MSI-X table/PBA offsets: four `GFXMSIX_VECT<n>_{ADDR_LO,ADDR_HI,MSG_DATA,CONTROL}` entries plus `GFXMSIX_PBA`.

Common numeric patterns visible in this chunk:

- BIF/RCC PF/VF decode registers use base index `2`.
- System indirect registers use base index `0`.
- RCC GFX MSI-X vector and PBA registers use base index `3`.
- Repeated offsets are intentional per-VF aliases. For example, each visible VF's MSI-X vector table starts at `0x0400`, and each visible VF's mailbox transmit registers start at `0x0136`.
- VF13-VF15 include `HDP_MEM_COHERENCY_FLUSH_ONLY_CNTL` at `0x00f9` and `HDP_MEM_COHERENCY_INVALIDATE_ONLY_CNTL` at `0x00fa`; VF16-VF23 omit those visible macros in this generated map.

## Control Flow

There is no runtime control flow in this chunk. Its macros affect later control flow indirectly through compile-time register selection:

1. Driver code includes this offset header, usually with the matching NBIF 6.3.1 shift/mask header.
2. Register table macros or token-pasting helpers select `reg...` and `reg..._BASE_IDX` symbols for a particular NBIF register.
3. MMIO helpers combine the offset with the base segment selected by `BASE_IDX`.
4. Reads, writes, or polling loops in the driver operate on the resulting hardware address.

A wrong macro name, offset, or base index would not create local control-flow changes in the header, but it can redirect downstream MMIO to the wrong VF, decode window, MSI-X table entry, mailbox register, or HDP flush/status register.

## State And Data Effects

The chunk has no mutable software state. It defines constants used to access hardware state owned by the NBIF/RCC blocks.

The hardware state represented by the constants includes per-VF bus-master and atomic-error status, doorbell aperture configuration, host data path coherency flush control, GPU HDP flush request/done status, pending transaction status, guest/host mailbox buffers and interrupts, VF MMIO index/data windows, RCC error/configuration state, RCC doorbell enablement, per-VF IOV identifiers, and MSI-X vector/PBA storage.

The `*_BASE_IDX` macros are as important as the offsets. Offset values repeat heavily across VF instances and address blocks; the base index disambiguates which aperture/segment the consumer should use. Treating offset values alone as unique IDs would be incorrect.

## Dependencies

- This header depends on the include guard opened earlier in the same file and closed at line 11287.
- Consumers depend on exact macro spelling for generated token-pasting register lists. The `regBIF_BX_DEV0_EPF0_VF<n>_...` and `regRCC_DEV0_EPF0_VF<n>_...` prefixes are part of the public compile-time contract.
- Field-level semantics are supplied by the matching NBIF 6.3.1 `*_sh_mask.h` header, not by this offset header.
- Absolute MMIO addresses require generated base-address data and access macros elsewhere in the AMDGPU codebase. This chunk only provides offsets and base-index selectors.
- The values are generated ASIC register-map data. The authoritative source database or generator is outside this chunk.

## Risks And Invariants

- Register-map fidelity is the primary invariant. Hand-editing any numeric value can silently misprogram NBIF/RCC hardware even when the driver still compiles.
- Offset and base-index pairs must remain synchronized. A correct offset with the wrong `BASE_IDX` can target the wrong aperture.
- Repeated offsets across VF instances are expected. Duplicate-value checks must account for per-VF names and base segments.
- The chunk starts mid-pair: `regBIF_BX_DEV0_EPF0_VF12_MM_DATA_BASE_IDX` has its offset macro in the previous chunk. Chunk-local pair validation must allow this boundary condition.
- The chunk closes the whole header. Any merged report must note that there is no following chunk after line 11287, and that include-guard closure is visible here.
- VF register groups are mostly regular but not perfectly identical. In particular, VF13-VF15 expose the two HDP memory flush/invalidate-only macros that VF16-VF23 do not show in this range.
- Macro renames are high risk because consumers often build symbol names using preprocessor concatenation instead of direct textual references.

## Unresolved Cross-Chunk References

- The opening include guard, license, earlier NBIF/RCC register groups, and the beginning of VF12 are in previous chunks.
- The matching offset macro for the first visible macro, `regBIF_BX_DEV0_EPF0_VF12_MM_DATA_BASE_IDX`, is outside this requested range.
- Field masks/shifts for these registers are outside this file, in the corresponding NBIF 6.3.1 shift/mask header.
- Runtime users that program BIF, RCC, mailbox, HDP flush, doorbell, IOV, and MSI-X registers are outside this chunk.
- Absolute base addresses and the implementation of MMIO read/write/update helpers are outside this chunk.
