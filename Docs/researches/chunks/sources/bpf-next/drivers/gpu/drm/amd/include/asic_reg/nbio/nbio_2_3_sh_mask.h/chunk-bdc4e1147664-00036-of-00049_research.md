## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated AMDGPU NBIO register bitfield mask/shift header. It defines C preprocessor constants for extracting or setting fields in NBIO/PCIe/SR-IOV-related registers. The visible range is declarative only: no functions, structs, includes, or executable logic appear here.

Important symbol groups:

- `BIF_BX_DEV0_EPF0_VF27/28/29/30_*`: repeated per-virtual-function register fields for SR-IOV VF 27 through VF 30.
- `*_MM_INDEX`, `*_MM_DATA`, `*_MM_INDEX_HI`: indirect MMIO index/data aperture fields.
- `RCC_DEV0_EPF0_VF*_RCC_ERR_LOG`: SR-IOV invalid register access and doorbell read access status bits.
- `*_RCC_DOORBELL_APER_EN`, `*_DOORBELL_SELFRING_GPA_APER_*`: doorbell aperture enable/base/size/mode fields.
- `*_BIF_BME_STATUS`, `*_BIF_ATOMIC_ERR_LOG`: bus-master/DMA and PCIe atomic operation error status/clear fields.
- `*_GPU_HDP_FLUSH_REQ` and `*_GPU_HDP_FLUSH_DONE`: per-engine HDP flush request/done bits for `CP0` through `CP9` and `SDMA0/1`.
- `*_MAILBOX_*`, `*_BIF_VMHV_MAILBOX`: VM/hypervisor mailbox data, valid/ack, and interrupt enable fields.
- `RCC_DEV0_EPF0_VF*_GFXMSIX_*`: MSI-X vector address/data/control fields and pending-bit array for four vectors.
- `PSWUSCFG0_1_*`: PCI/PCIe configuration-space field definitions for vendor/device IDs, command/status, bridge windows, MSI/MSI-X-related config, PCIe capabilities, AER, VC, ACS, multicast, LTR, ARI, L1 PM substates, Equalization Skip Mode, and lane equalization controls.

Dependencies are implicit rather than textual: downstream AMDGPU register access code likely combines these `*_SHIFT` and `*_MASK` constants with register address definitions from adjacent ASIC headers. The constants assume standard integer preprocessor use and mostly use `L`-suffixed masks, with widths ranging from 8/16-bit PCI config fields to full 32-bit fields.

Integration role: this header is ABI/hardware-interface relevant. It encodes the bit layout used when programming NBIO 2.3 hardware, especially PCIe bridge/config space, SR-IOV VF control, doorbells, interrupts, HDP coherency flushes, and error reporting. Correctness depends on exact names and bit positions matching the hardware register spec and companion address headers.

Risks and caveats:

- The chunk begins mid-definition and ends truncated at `PSWUSCFG0_1_PCIE_ESM_CAP_5__ESM_19P9G_MASK`, so file guards, includes, earlier VFs, later masks, and any closing content are not visible.
- The VF 27-30 blocks are highly repetitive; copy-generation errors would be easy to miss and could affect only one VF.
- Many status/error bits have paired clear bits, often at higher positions; misuse can accidentally clear latched hardware state.
- PCIe fields encode standardized config-space semantics, but this header exposes only masks/shifts, not allowed values or access rules.
- Some masks are full-width `0xFFFFFFFFL`; callers must still use the correct register width and access method.

Study notes: treat this file as generated hardware metadata, not hand-authored logic. When reading users of these macros, look for patterns like `(value & MASK) >> SHIFT` or register update helpers. The most useful mental grouping is: SR-IOV VF register windows first, then PCIe/bridge configuration and capability fields for `PSWUSCFG0_1`.
