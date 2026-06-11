## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO register bitfield header. It defines `_SHIFT` and `_MASK` macros for PCIe/NBIO configuration-space registers, primarily for `BIF_CFG_DEV0_EPF1_0_*` and then transitions into the `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` address block for `BIF_CFG_DEV0_EPF0_VF0_0_*`.

Purpose: provide compile-time constants for extracting or composing hardware register fields. There are no functions, types, or executable logic in this chunk.

Important symbol groups:
- PCIe capability and extended capability headers: `*_ENH_CAP_LIST`, `*_CAP_LIST`, `*_CAP_ID`, `*_CAP_VER`, `*_NEXT_PTR`.
- Advanced Error Reporting fields: `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, and TLP header/prefix logs.
- Resizable BAR and VF resizable BAR fields: `PCIE_BAR{1..6}_CAP/CNTL`, `PCIE_VF_RESIZE_BAR{1..6}_CAP/CNTL`.
- Virtualization/IOMMU-related capability fields: `ACS`, `ATS`, `PAGE_REQ`, `PASID`, `ARI`, `SRIOV`, and `MC`.
- PCIe link training/equalization fields: `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, lane equalization fields for lanes 0-15, and 16GT-specific equivalents.
- PCIe margining fields: `MARGINING_*` plus per-lane margining control/status fields for lanes 0-15.
- AMD GPU IOV vendor-specific fields: `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`, including SR-IOV shadow state, interrupt enable/status, reset control, HVVM mailbox registers, framebuffer allocation per VF, scheduler offsets, and scheduler DW payload registers.

Dependencies are implicit: consumers must combine these macros with register addresses from related AMD ASIC register headers and with driver helpers that read/write hardware registers. The visible chunk itself has no includes or guards, so those are outside this partial view.

Integration role: this file is ABI-adjacent hardware interface data for the AMD DRM driver. Correct masks and shifts are critical for PCI config emulation, SR-IOV/VF handling, PCIe error reporting, link management, BAR sizing, mailbox communication, and vendor-specific GPU virtualization control.

Risks:
- The file is highly repetitive and likely generated; manual edits are error-prone.
- Many fields are security- and isolation-relevant, especially `ACS`, `ATS`, `PASID`, `PRI`, `SRIOV`, mailbox, and per-VF framebuffer allocation fields.
- Mask width mismatches can silently corrupt neighboring hardware fields.
- The chunk starts and ends mid-file. The first visible token is incomplete, and the final visible definition ends with `...ATOMICOP_EGRESS_BLOCKED_SEVERITY_MASK 0x0`, which may be truncated by the chunk boundary rather than the actual file value.

Study notes:
- Naming pattern is consistent: `REGISTER__FIELD__SHIFT` gives bit offset; `REGISTER__FIELD_MASK` gives the bit mask.
- Many registers mirror PCIe spec concepts, so comparing field names against PCIe AER, SR-IOV, ATS, PASID, ACS, and link capability layouts helps interpret usage.
- For compiler or tooling research, this is a stress case for preprocessing-scale symbol tables: huge macro volume, long identifiers, repeated schema-like structure, and no semantic C constructs beyond `#define`.
