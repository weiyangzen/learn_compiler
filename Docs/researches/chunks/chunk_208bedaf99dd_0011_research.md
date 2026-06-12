# Chunk Research: chunk_208bedaf99dd_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 25026-27562

## Scope

This chunk is a middle slice of the generated NBIF 6.3.1 shift/mask header. It contains C preprocessor constants for register bit positions and bit masks in NBIF virtual-function and RCC register blocks. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside `BIF_BX_DEV0_EPF0_VF0_GPU_HDP_FLUSH_DONE`, after the first part of that register's shift definitions. It then completes the visible VF0 tail, covers full repeated definitions for `VF1` through `VF7`, and ends inside the early `VF8` block at `BIF_BX_DEV0_EPF0_VF8_BIF_ATOMIC_ERR_LOG`. The next chunk continues with the rest of VF8.

Visible address blocks include:

- `nbif_bif_bx_dev0_epf0_vf0_SYSPFVFDEC`, `nbif_bif_bx_dev0_epf0_vf1_SYSPFVFDEC`, through `nbif_bif_bx_dev0_epf0_vf7_SYSPFVFDEC`.
- `nbif_rcc_dev0_epf0_vf0_BIFPFVFDEC1`, `nbif_rcc_dev0_epf0_vf1_BIFPFVFDEC1`, through `nbif_rcc_dev0_epf0_vf7_BIFPFVFDEC1`.
- `nbif_rcc_dev0_epf0_vf0_BIFDEC2`, `nbif_rcc_dev0_epf0_vf1_BIFDEC2`, through `nbif_rcc_dev0_epf0_vf7_BIFDEC2`.
- The beginning of `nbif_bif_bx_dev0_epf0_vf8_BIFPFVFDEC1`.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Lines 25026-27562 contain 2,066 `#define` directives. The visible slice has 1,021 `__SHIFT` occurrences and 1,077 `_MASK` occurrences; the mismatch is expected because the chunk starts and ends mid-register.
- `VF1` through `VF7` each contribute the same repeated register-field shape. `VF0` is only the tail of its block, and `VF8` is only the beginning of its block.
- The generated constants use long integer mask literals with the `L` suffix, such as `0xFFFFFFFFL`, `0x80000000L`, and narrow masks such as `0x00000001L`.

Major visible register families are:

- HDP coherency and flush controls: `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_ONLY_CNTL`, `HDP_MEM_COHERENCY_INVALIDATE_ONLY_CNTL`, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE`. Flush request/done registers expose bit positions for `CP0` through `CP9`, `SDMA0`, `SDMA1`, and reserved engine bits `RSVD_ENG0` through `RSVD_ENG19`.
- BIF status and error logging: `BIF_BME_STATUS` has `DMA_ON_BME_LOW` and `CLEAR_DMA_ON_BME_LOW`; `BIF_ATOMIC_ERR_LOG` has unsupported-request atomic error status bits plus corresponding clear bits.
- Doorbell self-ring aperture programming: `DOORBELL_SELFRING_GPA_APER_BASE_HIGH`, `DOORBELL_SELFRING_GPA_APER_BASE_LOW`, and `DOORBELL_SELFRING_GPA_APER_CNTL` define full-width base fields plus enable, mode, and size fields.
- Transaction-pending state: `BIF_TRANS_PENDING` exposes master and slave pending bits.
- Mailbox data and handshaking: transmit and receive message buffer data words `MAILBOX_MSGBUF_TRN_DW0` through `DW3`, `MAILBOX_MSGBUF_RCV_DW0` through `DW3`, `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, and `BIF_VMHV_MAILBOX`.
- VF MMIO indirection: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` define offset, aperture, high-offset, and data fields for the per-VF `SYSPFVFDEC` block.
- RCC VF controls: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER`.
- Graphics MSI-X table/PBA fields: `GFXMSIX_VECT0` through `GFXMSIX_VECT3` address low/high, message data, vector control mask bit, and `GFXMSIX_PBA` pending bits.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time register metadata consumed by C code through token-pasting field helpers.

The typical consuming flow is:

1. A driver source includes `nbif_6_3_1_offset.h` and `nbif_6_3_1_sh_mask.h`.
2. Register access code reads or writes an NBIF/RCC register using an offset macro from the offset header.
3. Field helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or `WREG32_FIELD15_PREREG` paste the register and field names into the corresponding `__SHIFT` and `_MASK` constants from this header.
4. The resulting bit operations prepare values for MMIO writes or decode values from MMIO reads.

Incorrect values in this chunk can therefore alter runtime behavior indirectly by setting, clearing, or interpreting the wrong hardware bits for SR-IOV virtual functions, doorbell apertures, HDP flush signaling, mailbox handshakes, MSI-X vector state, or RCC configuration state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register fields that consumers use to affect NBIF virtual-function state.
- State reachable through consumers includes BME/DMA enable status, atomic error latches and clear bits, doorbell aperture base and enable state, HDP coherency flush request/done state, BIF transaction-pending status, PF/VF mailbox validity and acknowledgement state, MMIO index/data aperture state, RCC SR-IOV/doorbell/memsize reporting, and MSI-X vector/PBA state.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` form a request/completion relationship at the hardware-register level. The macros do not implement polling, but consumers can use the matching engine bit positions to request and observe flush completion.
- The repeated `VF1`-`VF7` blocks are intentionally isomorphic. A mismatch in one instance's mask or shift would be hard to detect at compile time because the macro names remain valid.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` directly includes this header with `nbif_6_3_1_offset.h` and uses the generated field macros for NBIF setup paths such as revision ID extraction, MC access, doorbell aperture control, and doorbell range programming.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`; for the same VF register names it supplies `reg...` offsets and base indexes, while this chunk supplies the field layout.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` includes `nbif_6_3_1_offset.h`; field-level use of this mask header is not visible there, but any shared NBIF register tables depend on the same generated register naming contract.
- Register access relies on AMDGPU helpers and macros such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15_PREREG`, `REG_SET_FIELD`, and `REG_GET_FIELD`, which expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings.
- Other NBIO/NBIF generated headers expose similar VF register shapes for related IP versions; they are comparison points but not substitutes for the NBIF 6.3.1 contract.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can compile cleanly while corrupting hardware programming.
- Field names are part of the API. Token-pasting consumers depend on exact register names, field names, and suffix conventions.
- The repeated VF blocks must remain synchronized unless the hardware register database intentionally differentiates a VF instance.
- Full-width masks such as `0xFFFFFFFFL` and top-bit masks such as `0x80000000L` should retain their unsigned hardware meaning when consumed by C expressions. Callers must avoid sign-extension assumptions when values are promoted.
- Clear bits in `BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG` are distinct from status bits. Treating clear masks as status masks, or writing status masks where clear masks are required, can leave latches uncleared or clear unintended state.
- Mailbox valid/ack fields encode a handshake. Consumers must preserve the transmit/receive directionality implied by `TRN_*` and `RCV_*`.
- MSI-X vector address low fields start at shift `0x2` with mask `0xFFFFFFFCL`, so consumers must preserve the alignment semantics rather than treating the low address as an arbitrary 32-bit value.
- The chunk starts and ends mid-register. Any local validator that expects every register to have complete shift/mask pairs will report false positives unless it accounts for cross-chunk continuation.
- Manual edits are high risk because this is a generated ASIC register header; changes should normally come from the authoritative register database or a narrowly justified hardware fix.

## Unresolved Cross-Chunk References

- Lines before 25026 contain the opening part of `BIF_BX_DEV0_EPF0_VF0_GPU_HDP_FLUSH_DONE`, including the earlier shift definitions for `CP0` through `RSVD_ENG13`.
- Lines after 27562 continue `BIF_BX_DEV0_EPF0_VF8_BIF_ATOMIC_ERR_LOG`, including the remaining masks and the rest of the VF8 register group.
- The full VF series likely continues beyond this chunk into later virtual-function instances; this chunk alone only covers complete `VF1`-`VF7` definitions plus partial `VF0` and `VF8`.
- Absolute register addresses require `nbif_6_3_1_offset.h` and the SOC15 base-address machinery; this chunk only provides field positions and masks.
- Runtime semantics for how often these VF fields are read or written are implemented outside this header in NBIF/NBIO, SR-IOV, mailbox, doorbell, MSI-X, and HDP flush paths.
- The generator source or hardware register database that explains block ordering, reserved-engine fields, and any VF-instance exceptions is not present in this chunk.
