## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 2.3 PCIe/BIF configuration space. It defines `#define` constants for register field shifts and masks, using the naming pattern:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

The visible region covers parts of several NBIO address blocks:

- End of `BIF_CFG_DEV0_EPF2_*`, mainly PCIe DPA, ACS, PASID, ARI, TPH requester, and TPH steering tag table fields.
- Full/large portion of `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, defining PF/function 3 PCI/PCIe config-space fields.
- Start of `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp`, defining VF0 config-space fields.
- Start of `nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp`, truncated immediately after `BIF_CFG_DEV0_EPF0_VF1_COMMAND`.

Important symbols are the prefixed register families rather than functions or types. `BIF_CFG_DEV0_EPF3_*` covers standard PCI config IDs, command/status, class/revision, BARs, capability pointers, PM capability, PCIe device/link capability/control/status, MSI/MSI-X, SATA capability, vendor-specific extended capabilities, AER error status/mask/severity, BAR sizing capability, power budget, DPA, ACS, PASID, ARI, and TPH requester tables. `BIF_CFG_DEV0_EPF0_VF0_*` mirrors a virtual function subset with PCIe, MSI/MSI-X, vendor-specific, AER, ATS, and ARI fields. The many `TPH_ST_TABLE_0` through `_63` definitions all share lower/upper 8-bit entry masks, indicating a repeated table layout.

There are no executable symbols, includes, structs, or inline helpers visible here. The dependency is entirely macro consumers elsewhere in the AMDGPU driver that read, write, compose, or decode MMIO/config-space register values. These macros likely pair with address macros from neighboring `*_offset.h` or register definition headers, but that is not visible in this chunk.

Integration role: this header is ABI/hardware-interface material. Driver code depends on these masks and shifts matching the ASIC register specification exactly. Fields like `COMMAND__BUS_MASTER_EN`, `DEVICE_CNTL__INITIATE_FLR`, `LINK_CNTL2__TARGET_LINK_SPEED`, `PCIE_UNCORR_ERR_*`, `MSI*`, `MSIX*`, `ATS_CNTL__ATC_ENABLE`, `PASID_CNTL__PASID_ENABLE`, and `ACS_CNTL__*` directly affect PCIe enumeration, virtualization, error handling, DMA/IOMMU behavior, interrupts, and power management.

Risks are mostly silent hardware misprogramming. A wrong mask or shift can corrupt adjacent bits, misreport PCIe capabilities, break SR-IOV VF behavior, disable error reporting, mishandle FLR, or expose unsafe peer-to-peer/IOMMU behavior through ACS/ATS/PASID fields. Because the chunk begins and ends mid-file, completeness cannot be checked here; the opening token appears truncated before `ANS_LAT_INDICATOR_BITS__SHIFT`, and the final line is cut at `#d`.

Study notes: read these macros as a register map, not logic. Group by prefix to understand which PCIe function or VF is being described. For field extraction, consumers should use `(value & MASK) >> SHIFT`; for writes, clear `MASK` before inserting shifted values. The repeated PF/VF blocks suggest generated hardware headers, so manual edits should be avoided unless synchronized with the source register database.
