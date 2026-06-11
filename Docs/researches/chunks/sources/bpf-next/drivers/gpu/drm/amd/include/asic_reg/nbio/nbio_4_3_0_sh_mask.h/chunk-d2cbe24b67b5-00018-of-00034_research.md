## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

Partial view of an AMD GPU NBIO 4.3.0 register shift/mask header. This chunk contains only C preprocessor constants, apparently generated from hardware register metadata, for PCIe/BIF configuration space fields on `DEV0_EPF0` virtual functions `VF7`, `VF8`, `VF9`, and part of `VF10`.

Purpose: provide bitfield extraction and composition constants for driver code that reads or writes NBIO/BIF PCIe configuration registers. The visible naming pattern is:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`

Important symbol groups:
- `BIF_CFG_DEV0_EPF0_VF{7,8,9,10}_*`: per-virtual-function PCIe config register fields.
- Basic PCI config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `HEADER`, `BIST`.
- BAR/config layout fields: `BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, min/max latency.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`.
- PCIe extended fields: `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- Interrupt capability fields: `MSI_*`, `MSIX_*`, including message address/data, masks, pending bits, table/PBA BAR indicator and offsets.
- Advanced Error Reporting: `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, header logs, and TLP prefix logs.
- Other PCIe enhanced capabilities: vendor-specific capability headers and ARI capability/control fields.

Dependencies are implicit C preprocessor use only; no includes or functions are visible in this chunk. This `*_sh_mask.h` file likely pairs with a register-offset header elsewhere, but that is not visible here and should not be assumed from this chunk alone.

Integration role: these constants are ABI/hardware-interface relevant. Driver code can use them to decode values read from MMIO/config registers, for example `(value & FIELD_MASK) >> FIELD_SHIFT`, or to prepare writes by shifting values into masked positions. The visible `addressBlock` comments show repeated hardware blocks such as `nbio_nbif0_bif_cfg_dev0_epf0_vf8_bifcfgdecp`.

Risks:
- The chunk starts mid-definition (`ASK 0x0000000FL`) and ends mid-`VF10` uncorrectable error mask block, so this is not a complete file view.
- These constants encode hardware contract details; incorrect masks/shifts can cause silent PCIe, SR-IOV, MSI/MSI-X, FLR, link training, or AER behavior changes.
- The header has no type safety, access-mode metadata, reset values, or write semantics. Status/error bits may require special handling not represented by masks alone.
- Repeated `VF` blocks are highly mechanical; manual edits would be error-prone.
- Some fields are reserved or control-sensitive, e.g. `INITIATE_FLR`, link retraining/disable bits, MSI/MSI-X enable bits, AER masks/severity.

Study notes:
- Treat this as generated hardware-description source, not hand-authored driver logic.
- Compare `VF8`, `VF9`, and `VF10` blocks structurally; they repeat the same PCIe config-space schema with only the VF number changed.
- Use the `MASK` and `SHIFT` pair together; masks alone preserve field position, shifts define normalized field values.
- The `L` suffix on masks keeps constants as long integer literals, common in kernel register headers.
- For behavior, look for call sites using these macros rather than trying to infer policy from this header.
