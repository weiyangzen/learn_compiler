## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a partial view of an AMDGPU NBIO 2.3 register bitfield mask/shift header. It contains preprocessor `#define`s for register fields associated with SR-IOV virtual functions, mostly `VF17` through `VF26`, with a tail from `VF16` and the beginning of `VF27`. The file provides symbolic bit positions and masks for hardware register programming; there is no executable logic in this chunk.

Important visible symbol families:

- `BIF_BX_DEV0_EPF0_VF*_MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`: indirect MMIO index/data access fields, including `MM_OFFSET`, `MM_APER`, and high offset bits.
- `RCC_DEV0_EPF0_VF*_RCC_ERR_LOG`: status bits for invalid SR-IOV register access and doorbell read access.
- `RCC_DEV0_EPF0_VF*_RCC_DOORBELL_APER_EN`: doorbell aperture enable bit.
- `RCC_DEV0_EPF0_VF*_RCC_CONFIG_MEMSIZE` and `RCC_CONFIG_RESERVED`: full 32-bit configuration fields.
- `RCC_DEV0_EPF0_VF*_RCC_IOV_FUNC_IDENTIFIER`: function identifier plus `IOV_ENABLE` at bit 31.
- `BIF_BX_DEV0_EPF0_VF*_BIF_BME_STATUS`: bus-master-enable related status and clear bit.
- `BIF_BX_DEV0_EPF0_VF*_BIF_ATOMIC_ERR_LOG`: unsupported-request atomic error status bits and matching clear bits at bits 16-19.
- `BIF_BX_DEV0_EPF0_VF*_DOORBELL_SELFRING_GPA_APER_*`: base high/low and control fields for doorbell self-ring GPA aperture.
- `BIF_BX_DEV0_EPF0_VF*_GPU_HDP_FLUSH_REQ` / `GPU_HDP_FLUSH_DONE`: per-engine HDP flush request/done bits for `CP0`-`CP9`, `SDMA0`, and `SDMA1`.
- `BIF_BX_DEV0_EPF0_VF*_MAILBOX_*`: transmit/receive message buffer DWORDs, mailbox control valid/ack bits, interrupt enable bits, and compact VM/HV mailbox fields.
- `RCC_DEV0_EPF0_VF*_GFXMSIX_VECT{0..3}_*` and `GFXMSIX_PBA`: MSI-X vector address/data/control and pending-bit masks for four graphics MSI-X vectors.

Dependencies are implicit: users of this header need the corresponding register address definitions elsewhere, because this file only defines field shifts and masks. The naming indicates integration with AMD NBIO/RCC/BIF register access code in the DRM AMDGPU driver, especially SR-IOV virtual function setup, mailbox signaling, doorbell aperture configuration, HDP flush synchronization, and MSI-X programming.

The visible pattern is highly repetitive per virtual function. `VF17` through `VF26` appear structurally identical in this chunk, with only the virtual-function number changing in macro names. This strongly suggests generated register headers where consistency is critical; hand edits would be risky.

Risks and gotchas:

- These constants encode hardware ABI. A wrong shift or mask can silently program the wrong register bits.
- Masks use `L` suffix, including `0x80000000L`; consumers should avoid signedness surprises by using appropriate unsigned register types.
- Many fields are full-width `0xFFFFFFFFL`, so callers must avoid shifting full-width values incorrectly.
- Status/clear fields share one register in places, for example atomic error status bits at low positions and clear bits at high positions; read-modify-write code must preserve semantics.
- The chunk starts and ends mid-file, so include guards, generated-file metadata, address macros, and adjacent VF definitions are not visible here.

Study notes: read this header as a hardware register schema, not as driver behavior. The important learning value is mapping each VF-scoped register block to its role: SR-IOV config/error reporting, doorbells, mailbox transport, HDP flush coordination, and MSI-X state. When tracing real behavior, search call sites for these macro names or for the corresponding non-`_SHIFT`/`_MASK` register-address symbols in adjacent NBIO headers.
