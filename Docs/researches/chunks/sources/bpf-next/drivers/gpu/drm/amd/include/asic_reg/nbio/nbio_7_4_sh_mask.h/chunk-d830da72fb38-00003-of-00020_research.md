## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.4 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for PCI/PCIe configuration space and NBIF/BIF device functions. There is no executable logic here; consumers include this header to compose, extract, or test hardware register fields safely by symbolic name.

Important symbol families visible:

- `BIF_CFG_DEV0_EPF1_0_*`: endpoint/function PCIe capability fields, including Device Cap/Control/Status 2, Link Cap/Control/Status 2, MSI/MSI-X, VSEC, VC resources, serial number, AER, Resizable BAR, DPA, ACS, ATS, PRI/Page Request, PASID, multicast, LTR, ARI, SR-IOV, TPH, DLF, 16GT PHY/equalization, margining, and GPU IOV vendor-specific registers.
- `BIF_CFG_DEV0_SWDS0_*`: downstream switch/bridge-like PCI config fields, including vendor/device ID, command/status, class codes, BAR/base/limit registers, bridge control, power management, and PCIe capability fields.
- Every field follows the same convention: `...__FIELD__SHIFT` gives the bit position, and `...__FIELD_MASK` gives the already-positioned bit mask, usually with `L` integer suffix.

Dependencies are implicit C preprocessor use only. The file depends on consuming AMDGPU/NBIO code knowing the matching register addresses from sibling ASIC register headers; this chunk only exposes bit layouts, not register offsets or access helpers. It is ABI/binary-tooling relevant because these constants encode hardware-visible PCIe configuration layouts and must match silicon documentation exactly.

Integration role: this header is part of the AMD DRM ASIC register include tree. It lets NBIO, SR-IOV, GPU virtualization, reset, error-reporting, PCIe link training, and BAR management code refer to register fields without hard-coded numeric literals. The repeated `CAP_ID/CAP_VER/NEXT_PTR` patterns model PCIe enhanced capability headers, while `MSI`, `MSIX`, `AER`, `ACS`, `ATS`, `PASID`, and `SRIOV` blocks map standard PCIe capability structures. The `GPUIOV` vendor-specific block exposes virtualization controls, interrupt status/enable fields, HVVM mailbox bits, framebuffer allocation per VF, and scheduler context dwords.

Risks and maintenance concerns:

- This chunk starts mid-token and ends mid-define, so it is only a partial view of the source file.
- Off-by-one shifts or wrong masks would directly corrupt register programming or status decoding; generated headers like this should be treated as source-of-truth data, not manually edited casually.
- Many fields are repeated per lane, BAR, VF, and scheduler block. Mechanical edits are high-risk because a single copied mask with the wrong lane/VF name could silently misroute hardware control.
- Several fields expose virtualization controls (`SRIOV`, `GPUIOV`, mailbox, VF framebuffer allocation, P2P over XGMI). Incorrect use by consumers could affect isolation, reset behavior, interrupt routing, or guest-visible resources.
- Reserved masks are present and should be preserved by read-modify-write callers unless hardware documentation says otherwise.

Study notes: read this file as a register map, not as normal C logic. The useful mental model is `value = (raw & MASK) >> SHIFT` for reads and `(field << SHIFT) & MASK` for writes. Group names encode the hardware block and register path: `BIF_CFG_DEV0_EPF1_0` appears to describe endpoint function 1 configuration, while `BIF_CFG_DEV0_SWDS0` describes a downstream-switch-style configuration block. The most behaviorally important areas in this chunk are PCIe error reporting, link/equalization state, SR-IOV/GPU IOV virtualization, mailbox signaling, BAR sizing, and ACS/ATS/PASID/PRI address-translation capabilities.
