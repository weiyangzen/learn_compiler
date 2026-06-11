## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 2.3, focused on SR-IOV virtual-function register blocks. It defines C preprocessor constants for field shifts and masks, not executable logic. The visible range covers repeated register definitions for `VF6` through part of `VF16`.

Important symbol patterns:

- `BIF_BX_DEV0_EPF0_VF<N>_*`: NBIF/BIF virtual-function registers for device 0, endpoint function 0.
- `RCC_DEV0_EPF0_VF<N>_*`: RCC-side register fields for the same VF indices.
- Every register field is represented as:
  - `...__FIELD__SHIFT`
  - `...__FIELD_MASK`
- Address-block comments group related generated definitions, such as:
  - `*_SYSPFVFDEC`
  - `*_BIFPFVFDEC1`
  - `*_BIFDEC2`

Major register groups visible:

- MMIO indirect access: `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`.
- SR-IOV/RCC status and configuration: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_IOV_FUNC_IDENTIFIER`.
- PCIe/BIF status: `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`, `BIF_TRANS_PENDING`.
- Doorbell GPA aperture: `DOORBELL_SELFRING_GPA_APER_BASE_HIGH`, `_LOW`, `_CNTL`.
- HDP coherency flush control: `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`.
- GPU HDP flush synchronization: `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE`, with bits for `CP0` through `CP9` and `SDMA0`/`SDMA1`.
- Mailbox transport/receive buffers and control: `MAILBOX_MSGBUF_TRN_DW0..3`, `MAILBOX_MSGBUF_RCV_DW0..3`, `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, `BIF_VMHV_MAILBOX`.
- MSI-X vector table and pending-bit array: `GFXMSIX_VECT0..3_{ADDR_LO,ADDR_HI,MSG_DATA,CONTROL}` and `GFXMSIX_PBA`.

Dependencies are implicit: this header is intended to be included by AMD DRM driver code that performs register reads/writes using these masks and shifts. It likely pairs with a companion address-offset header, because this file only provides bit layout metadata. No functions, structs, includes, or conditional compilation are visible in this chunk.

Integration role: these constants are ABI-adjacent hardware interface definitions. Driver code uses them to compose register values, extract bitfields, enable/disable doorbells and interrupts, poll transaction/flush completion bits, and interact with SR-IOV VF mailbox/MSI-X state. The repeated `VF<N>` blocks allow the same operations to be applied to different virtual functions with statically named register fields.

Risks and caveats:

- The chunk begins mid-definition and ends mid-block, so file guards, includes, earlier VF definitions, later `VF16` content, and any generation comments are unavailable.
- These constants must match hardware documentation exactly; off-by-one shifts or masks would cause silent register corruption.
- The repetition across VFs is high. Manual edits are risky because one VF block can diverge from the others accidentally.
- Masks use `L` suffixes and many full-width `0xFFFFFFFFL` values; consumers should be careful about signedness and register-width assumptions.
- Clear/status fields share registers, for example `BIF_ATOMIC_ERR_LOG` has low status bits and high clear bits. Write paths must avoid clearing unrelated status accidentally.

Study notes:

- Treat this as generated register metadata rather than hand-authored logic.
- Compare corresponding `VF7`, `VF8`, etc. blocks to understand the repeating hardware layout.
- For any behavior question, search call sites for specific symbols like `GPU_HDP_FLUSH_REQ__CP0_MASK`, `MAILBOX_CONTROL__TRN_MSG_VALID_MASK`, or `RCC_ERR_LOG__INVALID_REG_ACCESS_IN_SRIOV_STATUS_MASK`.
- To understand full register access, pair this shift/mask header with the matching offset/address header for `nbio_2_3`.
