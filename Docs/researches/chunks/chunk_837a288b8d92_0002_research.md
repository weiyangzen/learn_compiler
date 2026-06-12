# Chunk Research: chunk_837a288b8d92_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 2527-5055

## Scope

This chunk is a generated AMD NBIO 4.3.0 register field mask header section. It contributes preprocessor constants only: `__SHIFT` values and `_MASK` values for fields in SR-IOV virtual-function NBIF/RCC register blocks. There are no C functions, structs, or executable statements in the range.

The chunk starts inside the VF0 RCC PF/VF decode block at `RCC_DEV0_EPF0_VF0_RCC_CONFIG_MEMSIZE`, covers the VF0 RCC MSI-X table block, then covers complete VF1 through VF7 register mask sets, and ends inside the VF8 `GPU_HDP_FLUSH_DONE` definitions. Within this line range there are 2,065 `#define` lines grouped under 374 register comments.

## APIs And Macro Surface

The exported API is the macro namespace consumed by driver code and register helper macros. Each register field appears as:

- `<REGISTER>__<FIELD>__SHIFT`, the bit position of the field.
- `<REGISTER>__<FIELD>_MASK`, the already-shifted bitmask for that field.

Register families visible in this chunk include:

- VF0 partial RCC fields: `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, `RCC_IOV_FUNC_IDENTIFIER`, and `GFXMSIX_*`.
- VF1-VF7 full BIF PF/VF decode fields: BME status, atomic error logging, doorbell self-ring GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done, transaction pending, GFX address LUT bypass, mailbox data/control/interrupt fields, VM/HV mailbox fields, and MM index/data access fields.
- VF1-VF7 full RCC PF/VF decode fields: SR-IOV error logging, doorbell aperture enable, config memory size/reserved, IOV function identifier, and graphics MSI-X vector/PBA fields.
- VF8 partial BIF PF/VF decode fields through the start of `BIF_BX_DEV0_EPF0_VF8_GPU_HDP_FLUSH_DONE`.

The complete VF1-VF7 sets are mechanically repeated. Each complete VF contributes the same 274 field macros, with the virtual-function number embedded in the macro prefix. VF0 contributes only 44 macros in this chunk because earlier VF0 BIF/RCC fields are above the requested range; VF8 contributes 103 macros because its register block continues below the requested range.

## Control Flow

There is no runtime control flow in this chunk. It is declarative data exposed to the C preprocessor.

The implied use flow is external: code includes `nbio_4_3_0_offset.h` for register offsets and this file for field layout, then uses register helpers such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, or related AMDGPU access macros to pack, mask, read, and write hardware register fields. The addressBlock comments indicate hardware decode regions, not executable branches.

## State And Hardware Semantics

The macros describe state held in NBIO/RCC hardware registers:

- BME and atomic error state: `BIF_BME_STATUS` exposes `DMA_ON_BME_LOW` and a clear bit; `BIF_ATOMIC_ERR_LOG` exposes unsupported-request atomic error bits plus per-bit clear fields.
- Doorbell state: `DOORBELL_SELFRING_GPA_APER_*` holds a guest-physical aperture base, enable, mode, and size; `RCC_DOORBELL_APER_EN` controls RCC doorbell aperture exposure.
- HDP coherency state: `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, flush-only, invalidate-only, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE` expose per-engine CP0-CP9, SDMA0-SDMA1, and reserved-engine bits.
- Transaction/mailbox state: `BIF_TRANS_PENDING`, mailbox transmit/receive data words, mailbox control valid/ack bits, mailbox interrupt enables, and `BIF_VMHV_MAILBOX` VM/HV handshake fields.
- MM indirect access state: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` expose offset, aperture, data, and high-offset fields.
- RCC SR-IOV/config state: invalid-register-access and doorbell-read error log bits, config memory size/reserved fields, function identifier, and IOV enable.
- MSI-X state: four `GFXMSIX_VECT*` entries per visible RCC BIFDEC2 block, each with low/high message address, message data, and mask control, plus `GFXMSIX_PBA` pending bits.

These definitions do not allocate or mutate state themselves; they define bit positions for hardware state manipulated elsewhere.

## Dependencies

This header depends on the surrounding generated AMD ASIC register convention:

- The include guard and license are defined at the top of `nbio_4_3_0_sh_mask.h` outside this chunk.
- Register offsets and base indices are in the sibling `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`.
- Direct C includes of this mask header in the tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` and two SMU13 power-management files, `smu_v13_0_0_ppt.c` and `smu_v13_0_7_ppt.c`.
- Driver consumers rely on AMDGPU/SOC15 register access and field-packing helpers; this chunk supplies the mask/shift constants those helpers need.

The field names mirror hardware specification names. Meaning beyond bit placement, access permissions, reset values, and write-one-to-clear behavior is not encoded in this header and must be confirmed against the generated offset file, hardware docs, or consuming driver logic.

## Risks And Edge Cases

- This is generated register metadata. Manual edits risk desynchronizing field masks from the ASIC register database and from `nbio_4_3_0_offset.h`.
- The chunk boundaries split logical generated blocks. VF0 definitions in this report are incomplete without the previous chunk, and VF8 definitions are incomplete without the following chunk.
- Many fields are single-bit control/status fields, but some masks are full-width `0xFFFFFFFFL` fields. Callers must avoid applying `REG_SET_FIELD` assumptions where a raw full-register value is expected.
- Clear fields such as `CLEAR_DMA_ON_BME_LOW` and `CLEAR_UR_ATOMIC_*` are distinct from status fields. Treating clear masks as ordinary persistent state could acknowledge or clear hardware errors unintentionally.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` have identical per-engine bit layouts for complete VFs. Consumers must pair request and done registers correctly and use the right VF/PF namespace.
- MSI-X low address fields start at bit 2 with mask `0xFFFFFFFC`, so low two address bits are intentionally not represented. Code that builds message addresses must preserve the alignment semantics.
- The `L` suffix on masks means the literal type follows C `long` sizing rules. Kernel code typically handles these as unsigned 32-bit register values, but generated constants should not be widened or sign-interpreted carelessly.

## Unresolved Cross-Chunk References

- The VF0 BIFPFVFDEC1, VF0 SYSPFVFDEC, and beginning of VF0 RCC BIFPFVFDEC1 definitions are above line 2527.
- The VF8 `GPU_HDP_FLUSH_DONE` masks, remaining VF8 register families, and later VF blocks continue below line 5055.
- PF-level equivalents such as `BIF_BX_PF_GPU_HDP_FLUSH_DONE__CP*_MASK` and non-VF NBIO/RCC register fields are outside this chunk but are used by `nbio_v4_3.c`.
- Offset macros with `reg...` prefixes and `*_BASE_IDX` definitions are not in this file; they must be merged from `nbio_4_3_0_offset.h` to form concrete MMIO addresses.
- Runtime policy for SR-IOV VF setup, mailbox protocols, interrupt/MSI-X programming, and HDP flush polling lives in driver code and firmware interactions outside this generated header.
