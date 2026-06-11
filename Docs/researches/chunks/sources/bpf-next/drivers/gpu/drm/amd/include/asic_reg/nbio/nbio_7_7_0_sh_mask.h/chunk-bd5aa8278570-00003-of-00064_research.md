## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMD NBIO register bitfield header. It defines `#define` constants for register field shifts and masks, mostly PCIe configuration-space capabilities for AMD GPU NBIO 7.7.0. There are no functions, structs, includes, or executable logic visible here; its role is to provide symbolic bit positions for driver code that reads, writes, or decodes MMIO/config registers.

Important symbol families visible:

- `BIF_CFG_DEV0_EPF0_*`: tail of endpoint/function 0 PCIe capability fields, including lane equalization, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, DLF, 16 GT/s PHY, margining, VF resizable BAR, and AMD GPU IOV vendor-specific registers.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: vendor-specific GPU IOV fields for SR-IOV shadow state, reset control, hypervisor/VF mailbox words, context placement, total framebuffer allocation, per-VF framebuffer slices `VF0` through `VF15`, and scheduling DWORD payloads for UVD, VCE, and GFX.
- `BIF_CFG_DEV0_EPF1_*`: start of endpoint/function 1 PCI/PCIe config definitions, including standard PCI identity and command/status registers, BARs, MSI/MSI-X, PCIe capabilities, AER, resizable BAR, power budget, DPA, secondary PCIe capability, lane equalization, ACS/ATS/PRI/PASID/MC/LTR/ARI/SR-IOV/DLF/16GT fields.

The naming convention is consistent: each register field has a `__SHIFT` value and a corresponding `_MASK`. Consumers are expected to combine these constants with register read/modify/write helpers elsewhere. Masks use `L` suffixes and include both narrow 8/16-bit fields and full 32-bit fields like `0xFFFFFFFFL`.

Dependencies are implicit: this header depends on external code knowing the matching register addresses and access methods. This file only describes bit layout, not register offsets or semantics beyond field names. The comments such as `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` indicate the definitions are organized by hardware address blocks.

Integration role: AMDGPU/NBIO code can include this header to manipulate PCIe capabilities without hard-coded numeric bit positions. The visible chunk is especially relevant to virtualization and PCIe feature plumbing: SR-IOV enablement, VF BAR sizing, PASID/ATS/PRI support, AER status/masking, lane equalization, 16 GT/s status, and GPU IOV mailbox/framebuffer partition metadata.

Risks and caveats:

- Because this is low-level hardware ABI data, any incorrect mask or shift can silently corrupt register programming or decode status incorrectly.
- Many repeated lane and VF definitions are mechanically patterned; copy-generation errors would be hard to spot manually.
- Some field names contain repeated terms like `MASK_MASK` for error-mask registers; this is awkward but likely intentional from register/field naming and should not be “cleaned up” casually.
- The chunk begins and ends mid-file, so include guards, register address definitions, generation provenance, and adjacent field continuity are not visible.
- Several registers are marked `RESERVED` with full-width masks; downstream code should treat those carefully unless hardware documentation says otherwise.

Study notes: read this file as a hardware register map, not normal C logic. Pair each `*_MASK` with its `*__SHIFT` when extracting or composing field values. The EPF0 and EPF1 sections mirror many PCIe capabilities, so compare function prefixes carefully before using a macro. The vendor-specific GPU IOV block is the most AMD-specific portion visible and likely ties into SR-IOV/hypervisor management paths elsewhere in the driver.
