## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO register bitfield header. It contains only C preprocessor constants: `*_SHIFT` and `*_MASK` macros for extracting or composing PCI/PCIe configuration-space fields in NBIO 7.2.0 BIF device/function blocks. The view is partial: it begins mid-definition and ends inside `BIF_CFG_DEV2_EPF2_0_PCIE_DPA_CAP`.

Important visible symbol families:

- `BIF_CFG_DEV2_EPF0_0_*MARGINING*`: PCIe margining enhanced capability fields, including port status/control and lane 0-15 margining control/status. Each lane repeats receiver number, margin type, usage model, and payload fields.
- `BIF_CFG_DEV2_EPF1_0_*`: full visible field map for endpoint/function 1 under `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`.
- `BIF_CFG_DEV2_EPF2_0_*`: corresponding endpoint/function 2 field map, visible through the start of DPA capability fields.
- PCI config basics: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class codes, BARs, subsystem IDs, ROM BAR, interrupt line/pin.
- PCIe capabilities: `PMI_*`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, second-generation capability/control/status registers.
- Interrupt capability maps: `MSI_*`, `MSIX_*`, including 64-bit MSI data/mask/pending variants and MSI-X table/PBA fields.
- Extended capabilities: vendor-specific, AER, BAR, power budget, DPA, ACS, PASID, ARI, and TPH requester structures.
- AER registers expose uncorrectable/correctable error status, masks, severity, header logs, and TLP prefix logs.
- TPH requester includes capability/control plus a repetitive table `PCIE_TPH_ST_TABLE_0` through `PCIE_TPH_ST_TABLE_63`, each split into lower and upper 8-bit entries.

Dependencies are implicit preprocessor use only. This header defines constants and has no functions, types, includes, or runtime dependencies in the visible chunk. Consumers are expected to combine these masks/shifts with register read/write helpers elsewhere in the AMD DRM driver.

Integration role: this file is part of low-level ASIC register metadata. It lets driver code manipulate PCIe/NBIO hardware fields by symbolic names instead of hard-coded bit positions. The repeated EPF1/EPF2 blocks suggest separate PCIe endpoint-function configuration regions with mostly identical layouts, while the prefix distinguishes the target hardware function.

Risks and maintenance notes:

- This file is highly mechanical; manual edits are risky because a single wrong mask/shift silently corrupts hardware programming.
- Many fields use 16-bit or 32-bit masks with `L` suffixes. Call sites must use integer widths that preserve the full mask, especially values like `0x80000000L` and `0xFFFFFFFFL`.
- Names such as `*_MASK_MASK` are awkward but intentional: they describe the mask field inside a hardware “mask” register, not a typo by itself.
- Repeated EPF1/EPF2 and table definitions are prone to copy/paste drift; generation from authoritative register specs is preferable.
- The chunk boundary means nearby include guards, address definitions, register offsets, and helper macros are not visible, so no conclusions should be drawn about file-level structure beyond these bitfield definitions.

Study notes: read these macros as ABI between driver and hardware. A typical field operation is `(reg & FIELD_MASK) >> FIELD_SHIFT` for reads, or clearing `FIELD_MASK` then OR-ing `(value << FIELD_SHIFT) & FIELD_MASK` for writes. The most semantically important visible areas are PCIe link control/status, MSI/MSI-X interrupt programming, AER error reporting, ACS/PASID/ARI isolation and address-space features, and PCIe margining controls for per-lane diagnostics.
