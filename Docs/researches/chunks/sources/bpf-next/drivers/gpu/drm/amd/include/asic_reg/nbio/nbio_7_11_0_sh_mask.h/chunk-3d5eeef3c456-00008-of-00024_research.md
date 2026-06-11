## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is a register bitfield map for NBIO 7.11.0 PCIe/BIF configuration space. It defines only preprocessor constants, pairing `__SHIFT` and `__MASK` macros for many `BIF_CFG_*` registers so driver code can pack/unpack fields in MMIO or config-space values without hardcoding bit positions.

Important visible structure:
- The file is organized by `addressBlock` comments, each covering one device/function view such as `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, `dev0_epf6`, and the start of `dev0_epf7`.
- Naming is systematic: `BIF_CFG_<DEV>_<EPF>_<REGISTER>__<FIELD>__SHIFT/MASK`.
- The visible blocks cover standard PCI/PCIe config space and many extended capabilities:
  - Core ID/config: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/header/BIST, BARs, subsystem IDs.
  - PCIe capability: `PCIE_CAP`, `DEVICE_CAP/CNTL/STATUS`, `LINK_CAP/CNTL/STATUS`, `*_CAP2/CNTL2/STATUS2`.
  - Interrupts: `MSI_*`, `MSIX_*`.
  - Reliability/error handling: `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_CAP_CNTL`, header/prefix log registers.
  - Power and fabric features: `PMI_*`, `PWR_BUDGET_*`, `DPA_*`, `RTR_DATA*`.
  - Isolation/addressing virtualization features: `ACS_*`, `PASID_*`, `ARI_*`.
  - On `DEV1_EPF1`, the chunk also shows `SRIOV_*` and `VF_RESIZE_BAR*`, which are especially relevant to VF provisioning and BAR sizing.

Dependencies and integration role:
- This header depends only on the C preprocessor; there are no functions or types in the visible chunk.
- Its consumers are likely low-level AMD GPU/NBIO code that reads/writes config registers and needs exact bit encodings.
- The repeated per-endpoint layout means driver code can reuse common access logic while swapping register prefixes for different device/function instances.

Risks in this chunk:
- It is dense, repetitive, and typo-prone to edit manually; one wrong mask/shift would silently corrupt register programming.
- Many fields are endpoint-specific duplicates, so using the wrong prefix (`DEV1_EPF1` vs `DEV0_EPF6`) is an easy integration mistake.
- Capability presence is not uniform across visible blocks: `DEV1_EPF1` exposes SR-IOV/VF-resize definitions here, while `DEV0_EPF6` in this chunk does not. Callers must not assume every endpoint supports every capability just because macro patterns look similar.
- The chunk is partial: `DEV0_EPF7` begins but is truncated, so any study or tooling built from this excerpt alone will be incomplete.

Study notes:
- Read this file as a generated register dictionary, not hand-authored logic.
- For practical use, group macros by capability block rather than by endpoint first; the patterns are easier to compare that way.
- The most operationally important families in this excerpt are usually `COMMAND/STATUS`, BAR sizing/control, `DEVICE_*`, `LINK_*`, MSI/MSI-X, AER (`PCIE_*ERR*`), and virtualization (`SRIOV_*`, `PASID_*`, `ARI_*`).
- `__SHIFT` gives field position; `__MASK` gives the bit mask in register space. These macros are meant to be combined with standard bitfield extraction/insertion helpers elsewhere.
