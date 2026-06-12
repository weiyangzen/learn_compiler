# Chunk Research: chunk_272fe4c6dd20_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 5056-7582

## Scope And Purpose

This chunk is part of a generated AMD NBIO 4.3.0 shift/mask header. It exports C preprocessor constants for hardware register bitfield shifts and masks. The visible register families are for NBIF/RCC PCIe SR-IOV virtual functions, mainly `BIF_BX_DEV0_EPF0_VF8` through `VF15`, with the range starting inside VF8 and ending inside VF15.

There are no functions, structs, enums, runtime branches, local variables, or include statements in this range. The public API is entirely macro based:

- `<REGISTER>__<FIELD>__SHIFT` defines the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` defines the field mask in the same 32-bit register.
- Register block comments such as `// addressBlock: nbio_nbif0_bif_bx_dev0_epf0_vf10_BIFPFVFDEC1` group macros by generated hardware address block.

The chunk is declarative data for AMDGPU register programming code. It must be paired with register offset/address definitions elsewhere; this `*_sh_mask.h` file names fields and bit positions only.

## Register Family Map

- Lines 5056-5182: tail of `BIF_BX_DEV0_EPF0_VF8` BIF/PFVF definitions. The range starts after the `CP0` shift for `GPU_HDP_FLUSH_DONE`, then includes the rest of the `GPU_HDP_FLUSH_DONE` shifts and masks, `BIF_TRANS_PENDING`, `NBIF_GFX_ADDR_LUT_BYPASS`, four transmit and four receive mailbox message-buffer DWORDs, mailbox control/interrupt fields, and `BIF_VMHV_MAILBOX`.
- Lines 5184-5195: `nbio_nbif0_bif_bx_dev0_epf0_vf8_SYSPFVFDEC` indirect MMIO aperture fields: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- Lines 5198-5273: `RCC_DEV0_EPF0_VF8` RCC status/configuration and MSI-X field definitions, including `RCC_ERR_LOG`, doorbell aperture enable, config memory size/reserved fields, IOV function identifier, MSI-X vectors 0-3, and pending-bit array.
- Lines 5276-5608: complete visible `VF9` pattern, covering BIF/PFVF fields, indirect MM fields, RCC status/configuration, and RCC MSI-X vectors/PBA.
- Lines 5611-5943: complete visible `VF10` pattern with the same BIF, mailbox, MM, RCC, and MSI-X groups.
- Lines 5946-6278: complete visible `VF11` pattern with the same groups.
- Lines 6281-6613: complete visible `VF12` pattern with the same groups.
- Lines 6616-6948: complete visible `VF13` pattern with the same groups.
- Lines 6951-7283: complete visible `VF14` pattern with the same groups.
- Lines 7286-7582: first part of the `VF15` pattern, through `RCC_DEV0_EPF0_VF15_GFXMSIX_VECT1_ADDR_HI__MSG_ADDR_HI__SHIFT`. The matching mask and later VF15 MSI-X vector fields continue after this chunk.

## API Surface

The macros exported in this chunk define bit encodings for several recurring virtual-function register groups:

- `BIF_BME_STATUS`: `DMA_ON_BME_LOW` status and `CLEAR_DMA_ON_BME_LOW` clear bit.
- `BIF_ATOMIC_ERR_LOG`: unsupported-request atomic error bits for opcode, request-enable-low, length, and non-relaxed/non-request attributes, plus clear bits in the upper halfword.
- `DOORBELL_SELFRING_GPA_APER_BASE_HIGH`, `..._BASE_LOW`, and `..._CNTL`: 64-bit doorbell aperture base components and enable/mode/size control fields.
- `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_ONLY_CNTL`, and `HDP_MEM_COHERENCY_INVALIDATE_ONLY_CNTL`: one-bit HDP flush/invalidate trigger address fields.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE`: 32 one-bit slots for engines `CP0`-`CP9`, `SDMA0`, `SDMA1`, and `RSVD_ENG0`-`RSVD_ENG19`.
- `BIF_TRANS_PENDING`: master/slave transaction-pending bits.
- `NBIF_GFX_ADDR_LUT_BYPASS`: one-bit LUT bypass control.
- `MAILBOX_MSGBUF_TRN_DW0`-`DW3` and `MAILBOX_MSGBUF_RCV_DW0`-`DW3`: full 32-bit message payload fields.
- `MAILBOX_CONTROL` and `MAILBOX_INT_CNTL`: transmit/receive valid/ack handshake bits and interrupt enables.
- `BIF_VMHV_MAILBOX`: compact VM/HV mailbox control with interrupt enables, 4-bit transmit/receive data fields, valid bits, and ack bits.
- `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`: indirect MM register address/data interface, including a 31-bit offset, aperture select bit, full data field, and high offset field.
- `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER`: RCC-side SR-IOV error/configuration fields.
- `RCC_GFXMSIX_VECT<n>_{ADDR_LO,ADDR_HI,MSG_DATA,CONTROL}` and `RCC_GFXMSIX_PBA`: MSI-X table/PBA field definitions for vectors 0-3 where complete in this chunk.

## Control Flow

There is no runtime control flow. The ordering is generated and structural:

1. Each virtual function's BIF/PFVF decode block defines status, error, doorbell, HDP flush, transaction, LUT, and mailbox fields.
2. Each visible `SYSPFVFDEC` block defines the indirect MM aperture fields for the same virtual function.
3. Each RCC `BIFPFVFDEC1` block defines error/config/identity fields.
4. Each RCC `BIFDEC2` block defines MSI-X vector and pending-bit fields.
5. The pattern repeats by incrementing the virtual-function suffix from `VF8` to `VF15`.

The chunk boundaries interrupt this declarative order: the first line is not the start of the VF8 register family, and the final line is not the end of the VF15 MSI-X family.

## State And Data Model

This header stores no mutable software state. It models hardware state as compile-time constants for read, write, and read-modify-write operations performed elsewhere.

The modeled hardware state includes:

- Per-VF PCIe bus-master, atomic-error, transaction-pending, and SR-IOV access state.
- Per-VF doorbell aperture base/control state, including size and mode fields.
- Per-VF HDP coherency flush request/done state, split by graphics command processors, SDMA engines, and reserved engine slots.
- Per-VF mailbox payload and handshake state for guest/host or VM/HV communication.
- Per-VF indirect MM aperture state used to index and read/write larger register spaces.
- RCC-side error logging, doorbell aperture gating, memory-size/configuration, IOV identity, and MSI-X interrupt-delivery state.

The critical invariant is the pairing of every `*_MASK` with its corresponding `*__SHIFT`. Callers can compile successfully while extracting or composing incorrect register values if a mask from one VF, vector, or field is paired with a shift from another.

## Dependencies And Integration Points

- Direct language dependency is only the C preprocessor; these macros are consumed by C source and other headers.
- The surrounding file-level include guard and earlier macro definitions are outside this chunk.
- Register offset/address headers for NBIO 4.3.0 are required to turn these field definitions into actual MMIO accesses.
- AMDGPU register helpers and low-level SR-IOV, PCIe, mailbox, interrupt, doorbell, and HDP-flush code depend on these names and bit encodings.
- The repeated naming convention ties these macros to generated ASIC register databases; downstream code often constructs register operations by combining a register address macro from another file with the `__SHIFT` and `_MASK` macros here.

## Risks

- Boundary truncation: line 5056 omits `BIF_BX_DEV0_EPF0_VF8_GPU_HDP_FLUSH_DONE__CP0__SHIFT`, which is on line 5055, and the final VF15 MSI-X vector definitions continue after line 7582.
- Generated-data drift: this file is likely generated from hardware register descriptions. Manual edits or regeneration from the wrong NBIO database would silently misprogram hardware while still compiling.
- Repetition risk: the VF9-VF14 blocks are highly repetitive. A single off-by-one suffix, vector number, mask, or shift can be hard to detect visually.
- Full-width field risk: payload/config macros using `0xFFFFFFFFL` represent intentional full-register fields, not missing subfield definitions.
- Reserved engine bits: `RSVD_ENG0`-`RSVD_ENG19` are exposed as bit definitions. Callers need external hardware knowledge before treating reserved engine slots as programmable features.
- Handshake semantics are not encoded: mailbox valid/ack and interrupt-enable fields require ordering and polling rules from driver code or hardware documentation; this chunk only gives bit locations.
- MSI-X address alignment is implied by masks: `MSG_ADDR_LO` uses shift `0x2` and mask `0xFFFFFFFCL`, so callers must preserve the low alignment bits according to PCIe MSI-X semantics.

## Unresolved Cross-Chunk References

- Earlier lines define the start of the `VF8` block, including `BIF_BX_DEV0_EPF0_VF8_GPU_HDP_FLUSH_REQ` and the first `GPU_HDP_FLUSH_DONE` shift.
- Later lines finish `RCC_DEV0_EPF0_VF15_GFXMSIX_VECT1_ADDR_HI`, the rest of VF15 MSI-X vectors, and the subsequent address blocks.
- The file-level header guard, license/provenance comments, and preceding NBIO register families are outside this chunk.
- Register address macros and call sites that use these masks are outside this `*_sh_mask.h` chunk.
- Runtime sequencing for HDP flushes, mailbox handshakes, doorbell aperture programming, SR-IOV error clearing, and MSI-X table programming must be resolved from other driver code and hardware documentation.
