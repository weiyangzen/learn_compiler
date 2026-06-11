## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

**Purpose:** Partial auto-generated bitfield header for AMD NBIO 2.3 register programming. This chunk is a dense map of `__SHIFT` and `__MASK` macros for PCI/PCIe configuration-space-style registers under `BIF_CFG_DEV0_EPF0_VF*` address blocks, covering the tail of `VF5` and large repeated blocks for `VF6`, `VF7`, and `VF8`.

**Important symbols/configuration:**
- Naming pattern is consistent: `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>__SHIFT/MASK`.
- Visible register families per VF:
  - Base PCI config header: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class/interface, BARs, subsystem IDs, interrupt line/pin.
  - PCIe capability: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
  - Interrupt capability: `MSI_*`, `MSIX_*`.
  - Error reporting: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS/MASK/SEVERITY`, `PCIE_CORR_ERR_STATUS/MASK`, `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_HDR_LOG*`, `PCIE_TLP_PREFIX_LOG*`.
  - Virtualization / advanced PCIe features: `PCIE_ATS_*`, `PCIE_ARI_*`, vendor-specific enhanced caps.
- Notable control bits exposed:
  - FLR: `DEVICE_CAP__FLR_CAPABLE`, `DEVICE_CNTL__INITIATE_FLR`.
  - Link retrain/power management: `LINK_CNTL__RETRAIN_LINK`, `COMMON_CLOCK_CFG`, `CLOCK_POWER_MANAGEMENT_EN`.
  - Advanced features: `LTR_EN`, `OBFF_EN`, `TEN_BIT_TAG_REQUESTER_ENABLE`, `ARI_FORWARDING_EN`, `ATOMICOP_REQUEST_EN`.
  - MSI/MSI-X shape is fully represented, including message address/data and table/PBA layout fields.

**Dependencies and integration role:**
- This header provides only bit positions/masks, not register addresses or accessors. It therefore depends on companion address definitions and on calling code that composes read/modify/write operations with these macros.
- Comments like `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf6_bifcfgdecp` show the integration boundary: these macros describe per-VF config-space register layouts for NBIF/BIF blocks.
- Semantics closely track PCIe spec fields, so users of this header must already know which registers are RW, RW1C, capability-linked, or status-only.

**Risks:**
- Very high duplication across `VF6`, `VF7`, `VF8`; any generator or copy/paste mistake would be hard to spot manually.
- This chunk is partial on both ends: it starts mid-token (`PTABLE_LATENCY__SHIFT`) and ends mid-definition (`VF8_0_PCIE_UNCORR_ERR_STATUS...`), so completeness cannot be assumed from this view.
- Macros encode raw masks only; misuse without shifting/masking discipline can silently program wrong PCIe fields.
- Some fields are marked `RESERVED` or have awkward names like `DRS_SUPPORTEDRESERVED`, which is a cue to avoid casual writes.

**Study notes:**
- Read this as a schema, not logic. The main value is understanding the repeated per-VF PCIe capability surface exported by the hardware.
- Start with one VF block, such as `VF6`, and treat later VF blocks as replication of the same register model.
- Good anchor registers for understanding the file are:
  - `DEVICE_CNTL` / `DEVICE_CNTL2` for feature enablement,
  - `LINK_CNTL` / `LINK_STATUS2` for link training/equalization,
  - `MSI_MSG_CNTL` and `MSIX_MSG_CNTL` for interrupt mode,
  - `PCIE_UNCORR_ERR_*` and `PCIE_CORR_ERR_*` for AER behavior.
- If tracing runtime behavior later, correlate writes to these masks with VF lifecycle events: enumeration, BAR setup, MSI/MSI-X enable, FLR, link management, and AER handling.
