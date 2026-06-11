## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register bitfield mask/shift header. It defines C preprocessor constants for PCI/PCIe configuration-space fields for NBIO 7.7.0 BIF config endpoint functions, mainly `DEV0_EPF5_1`, `DEV0_EPF6_1`, and the beginning of `DEV0_EPF7_1`. The visible content is data-only: no functions, structs, includes, or executable logic.

Important symbols follow a consistent convention:

- `BIF_CFG_DEV0_EPF{N}_1_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF{N}_1_<REGISTER>__<FIELD>_MASK`

Visible register groups include standard PCI config header fields such as `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class-code fields, `BASE_ADDR_1` through `BASE_ADDR_6`, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, and latency/grant fields.

The chunk also covers many PCIe capability and extended capability layouts:

- Power management: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
- PCIe device/link capability and control: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus `*_CAP2`, `*_CNTL2`, `*_STATUS2`.
- MSI/MSI-X: `MSI_MSG_CNTL`, address/data/mask/pending registers, `MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA`.
- SATA capability/IDP windows: `SATA_CAP_0`, `SATA_CAP_1`, `SATA_IDP_INDEX`, `SATA_IDP_DATA`.
- Advanced Error Reporting: `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, header logs, and TLP prefix logs.
- BAR enhanced capability: `PCIE_BAR_ENH_CAP_LIST`, `PCIE_BAR{1..6}_CAP`, `PCIE_BAR{1..6}_CNTL`.
- Power budget and DPA: `PCIE_PWR_BUDGET_*`, `PCIE_DPA_*`, substate power allocation entries.
- Isolation/addressing capabilities: `PCIE_ACS_*`, `PCIE_PASID_*`, `PCIE_ARI_*`.

Dependencies are implicit: consumers need this header together with matching register address headers and AMDGPU register access helpers elsewhere. These macros only describe bit positions and masks; they do not identify MMIO offsets in this visible chunk. Integration role is to let driver code safely extract, test, and compose NBIO PCIe config fields using named constants instead of hard-coded bit values.

Risks are mostly ABI/hardware-definition risks. A wrong mask or shift can silently program PCIe capabilities, BAR sizing, MSI/MSI-X, ACS/PASID/ARI, or AER behavior incorrectly. Many blocks are mechanically repeated across `EPF5`, `EPF6`, and `EPF7`; copy-generation mistakes would be easy to miss in review. Some macro names contain doubled words such as `*_MASK_MASK`, which appear intentional because the field itself is named `*_MASK`, but they can be confusing in call sites.

Study notes: treat this file as register-definition source, not policy. The visible chunk maps PCIe config-space semantics to AMD NBIO endpoint-function namespaces. When reading users of these macros, verify both the endpoint function prefix and the field width: several fields are multi-bit masks, not booleans, for example link width/speed, payload size, AER severity/status, BAR size, DPA substate, PASID width, and ACS vector size.
