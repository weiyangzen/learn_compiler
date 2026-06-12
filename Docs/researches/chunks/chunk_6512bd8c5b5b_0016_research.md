# Chunk Research: chunk_6512bd8c5b5b_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 37236-38900

## Scope And Role

This chunk is the final part of AMD NBIO 7.9.0's generated `*_sh_mask.h` register-field header. It contains only preprocessor definitions for register field shifts and masks, plus generated address-block comments and the closing `#endif` of the header guard. There are no functions, structs, enums, storage definitions, branches, loops, or direct MMIO accesses in this range.

The public surface is a generated C macro API following the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention. Runtime AMDGPU/NBIO code combines these constants with the matching register offset definitions from `nbio_7_9_0_offset.h` and register helper macros to compose, extract, clear, poll, or acknowledge hardware register fields.

The range starts in the middle of the `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG` field set, then covers the remainder of VF3 and complete repeated register-field groups for virtual functions VF4, VF5, VF6, and VF7. The chunk ends at the file-level `#endif`.

## APIs And Register Macro Surface

The first visible lines complete `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG`:

- Clear bits for unsupported-request atomic opcode, request-enable-low, length, and non-relaxed/order-related atomic status are shifted at bits `0x10` through `0x13`.
- Status masks for `UR_ATOMIC_OPCODE`, `UR_ATOMIC_REQEN_LOW`, `UR_ATOMIC_LENGTH`, and `UR_ATOMIC_NR` occupy low bits `0x00000001L` through `0x00000008L`.
- Clear masks occupy bits `0x00010000L` through `0x00080000L`.

For each visible BIF virtual function instance, the chunk defines the same main NBIF/BIFPFVFDEC1 register families. VF3 is partial because its `BIF_BME_STATUS` and the first `BIF_ATOMIC_ERR_LOG` shifts are before the chunk; VF4 through VF7 are complete in this range.

The BIF PF/VF decode register families include:

- `BIF_BME_STATUS`: `DMA_ON_BME_LOW` status and `CLEAR_DMA_ON_BME_LOW` clear bit.
- `BIF_ATOMIC_ERR_LOG`: unsupported atomic-request status bits and matching high-bit clear fields.
- `DOORBELL_SELFRING_GPA_APER_BASE_HIGH` and `_LOW`: full-width doorbell self-ring GPA aperture base fields.
- `DOORBELL_SELFRING_GPA_APER_CNTL`: aperture enable, mode, and size fields.
- `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_ONLY_CNTL`, and `HDP_MEM_COHERENCY_INVALIDATE_ONLY_CNTL`: one-bit flush or invalidate address/control fields.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE`: per-engine request and done bits for `CP0` through `CP9`, `SDMA0`, `SDMA1`, and reserved engines `RSVD_ENG0` through `RSVD_ENG19`, covering all 32 bits of the register.
- `BIF_TRANS_PENDING`: master and slave transaction-pending status bits.
- `NBIF_GFX_ADDR_LUT_BYPASS`: single `LUT_BYPASS` control bit.
- `MAILBOX_MSGBUF_TRN_DW0` through `DW3` and `MAILBOX_MSGBUF_RCV_DW0` through `DW3`: full-width mailbox transmit and receive data words.
- `MAILBOX_CONTROL`: transmit valid/ack and receive valid/ack handshake bits.
- `MAILBOX_INT_CNTL`: valid and ack interrupt enable bits.
- `BIF_VMHV_MAILBOX`: VM-to-hypervisor mailbox interrupt enables, transmit/receive data fields, valid bits, and ack bits.

For each visible `SYSPFVFDEC` address block, the chunk exposes:

- `MM_INDEX`: `MM_OFFSET` in bits 0-30 and `MM_APER` in bit 31.
- `MM_DATA`: full-width indexed MMIO data.
- `MM_INDEX_HI`: full-width high offset component.

For each visible RCC `BIFPFVFDEC1` block, the chunk exposes:

- `RCC_ERR_LOG`: invalid register access in SR-IOV status and doorbell read access status.
- `RCC_DOORBELL_APER_EN`: `BIF_DOORBELL_APER_EN`.
- `RCC_CONFIG_MEMSIZE` and `RCC_CONFIG_RESERVED`: full-width configuration fields.
- `RCC_IOV_FUNC_IDENTIFIER`: function identifier in bit 0 and `IOV_ENABLE` in bit 31.

For each visible RCC `BIFDEC2` block, the chunk exposes MSI-X table/PBA fields:

- `GFXMSIX_VECT0` through `GFXMSIX_VECT3` address-low, address-high, message-data, and control registers.
- Address-low fields use `MSG_ADDR_LO` shifted by 2 with mask `0xFFFFFFFCL`, reflecting the aligned low-address encoding.
- Address-high and message-data fields are full-width.
- Vector control exposes the one-bit `MASK_BIT`.
- `GFXMSIX_PBA` exposes pending bits 0 and 1.

## Control Flow

There is no executable control flow in this header chunk. All behavior is indirect: consumers include this header and use the macros in compile-time expressions when performing register read/modify/write operations.

The field names imply several hardware workflows implemented elsewhere:

- BME and atomic error handling code may read status bits, then write the corresponding clear fields.
- Doorbell aperture setup code may program GPA base high/low fields and aperture enable/mode/size controls per virtual function.
- HDP coherency code may request register or memory flush/invalidate operations and then observe `GPU_HDP_FLUSH_DONE` bits after writing matching request bits.
- BIF transaction quiesce paths may poll master/slave pending status before reset, power, or virtualization transitions.
- Mailbox users may write transmit data dwords, set transmit valid, wait for transmit ack, observe receive valid, read receive dwords, and issue receive ack.
- VMHV mailbox users may use a compact data/valid/ack protocol with optional transmit-ack and receive-valid interrupts.
- Indexed MMIO paths may select an offset with `MM_INDEX`/`MM_INDEX_HI` and transfer payload through `MM_DATA`.
- RCC/SR-IOV management code may inspect invalid-access and doorbell-read violations, enable doorbell apertures, expose memory size/reserved configuration, and identify whether a function is IOV-enabled.
- MSI-X setup code may program per-vector message address/data, mask individual vectors, and inspect pending bits.

The required ordering, locking, write-one-to-clear semantics, delays, polling intervals, and register access permissions are not represented in the macro constants.

## State And Invariants

This chunk defines state layout only. The hardware state represented by the macros is per-virtual-function NBIF/BIF/RCC register state for VF3 through VF7.

Important state classes include:

- Error and clear state: BME-low DMA status, unsupported atomic request causes, invalid SR-IOV register access, doorbell read access, and the corresponding clear fields where present.
- Doorbell state: self-ring GPA aperture base high/low, aperture enable, mode, and size, plus RCC doorbell aperture enable.
- Coherency flush state: HDP register/memory flush and invalidate controls and per-engine GPU HDP flush request/done bits.
- Engine bitmap state: `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` consistently map bit 0-9 to CP engines, bit 10-11 to SDMA engines, and bit 12-31 to reserved engine slots.
- Transaction state: BIF master and slave pending indicators.
- Address translation state: NBIF graphics address LUT bypass.
- Mailbox state: transmit and receive message buffers, valid/ack handshakes, interrupt enables, and VMHV compact mailbox valid/ack/data bits.
- Indirect MMIO state: low offset, aperture selector, high offset, and data register for indexed accesses.
- RCC configuration state: memory size, reserved config, function identifier, and IOV enable.
- MSI-X state: four vector address/data/control entries and a two-bit pending-bit array.

The repeated generated pattern is a key invariant: for VF4, VF5, VF6, and VF7, the register families and field layouts are structurally identical except for the `VF<n>` prefix. VF3 follows the same pattern but this chunk begins after the first few VF3 fields. Any code generation, parser, or documentation merger should preserve that per-VF regularity while respecting the chunk boundaries.

## Dependencies

The macros depend only on the C preprocessor and the surrounding include guard at compile time. They are useful only with external register-address and helper context:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h` supplies the matching `reg...` register offsets and base-index macros for these field names.
- AMDGPU register helper macros provide field insertion/extraction and read/modify/write mechanics using this `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` scheme.
- Runtime NBIO, SR-IOV, doorbell, HDP flush, mailbox, indirect-MMIO, and MSI-X handling code determines when these fields are read or written.
- Hardware generator inputs or AMD register specifications are needed for reset values, read/write permissions, enumerated values, clear semantics, and timing requirements.

Neighboring NBIO generated headers for other ASIC versions may have similar names, but they are not interchangeable ABI contracts. The `nbio_7_9_0` offset and mask headers must be used together.

## Risks And Edge Cases

- Generated shift/mask headers compile even if a constant is wrong. An incorrect mask can corrupt neighboring hardware fields, miss a status bit, fail to clear an error, or acknowledge the wrong interrupt/condition.
- The chunk starts inside `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG`; the register comment and first status shifts are outside this range. A per-register summary must merge with the previous chunk.
- VF3 lacks visible `BIF_BME_STATUS` definitions in this chunk, while VF4-VF7 include them. This is a chunk-boundary artifact, not necessarily a hardware layout difference.
- Several field names imply clear or acknowledge semantics, but the header does not say whether writes are write-one-to-clear, self-clearing, read-only, sticky, or require a readback.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` expose full 32-bit bitmaps including reserved engines. Consumers should avoid treating reserved bits as usable engine identifiers without hardware guidance.
- Address-low MSI-X fields mask off low alignment bits with `0xFFFFFFFCL`; callers must not assume this macro stores the complete raw low address without alignment handling.
- High-bit and full-width masks use `L`-suffixed constants such as `0x80000000L` and `0xFFFFFFFFL`. Existing AMD helper conventions should be followed to avoid signedness and promotion issues in generic tooling.
- The final line is `#endif`; appending generated content or merging chunks incorrectly around this boundary can break the header guard structure.

## Unresolved Cross-Chunk References

- Lines before 37236 contain the start of `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG` and the VF3 `BIF_BME_STATUS` definitions, needed for a complete VF3 BIFPFVFDEC1 register summary.
- Earlier chunks likely contain the corresponding VF0-VF2 register groups. This chunk only covers the tail of VF3 and VF4-VF7.
- The matching offset definitions in `nbio_7_9_0_offset.h` are outside this chunk and are required to map these field layouts to actual register addresses and base indices.
- Runtime consumers are not visible here. Any behavioral claims about doorbell setup, HDP flush polling, mailbox handshakes, SR-IOV error handling, indirect MMIO, or MSI-X programming are inferred from generated register and field names, not from executable code in this chunk.
- Reset defaults, access permissions, enumerated field meanings, and required sequencing are not present in this `*_sh_mask.h` range.
