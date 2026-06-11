## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 7.2.0 PCIe/BIF configuration space. It defines only preprocessor constants: `__SHIFT` values and `MASK` values for extracting or constructing hardware register fields. There is no executable logic, type definition, or include dependency visible in this slice.

Important symbol families visible here:

- `BIF_CFG_DEV0_EPF5_*`: PCI config-space fields for endpoint function 5, including PCI command/status, PM capability, PCIe capability, MSI/MSI-X, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, ARI, and TPH requester tables.
- `BIF_CFG_DEV0_EPF6_*`: same pattern for endpoint function 6. The field layout largely mirrors EPF5.
- `BIFPLR0_*`: beginning of another address block, `nbio_pcie0_bifplr0_cfgdecp`, starting with vendor/device ID and PCI command fields.
- Repeated PCIe capability groups include `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `LINK_CAP2`, `MSI_*`, `MSIX_*`, `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_BAR*_CAP/CNTL`, `PCIE_ACS_*`, `PCIE_PASID_*`, `PCIE_ARI_*`, and `PCIE_TPH_*`.

Integration role: this header is meant to be consumed by AMDGPU/NBIO code that reads or writes MMIO/config-space registers. Callers combine these masks and shifts with register access helpers from elsewhere to test feature bits, program capabilities, clear/report PCIe errors, manage MSI/MSI-X metadata, configure BAR sizing, or inspect link state. The `addressBlock` comments partition generated definitions by hardware register block, which is useful when matching symbols back to the ASIC register database.

Dependencies are implicit rather than expressed: the constants depend on the NBIO 7.2.0 hardware register layout and PCIe capability encoding. The visible file fragment assumes users know the paired address/header definitions elsewhere; this `_sh_mask` header provides field positions, not register addresses.

Risks:

- Misusing EPF5 constants for EPF6 or `BIFPLR0` constants can silently target the wrong logical function/block if paired with the wrong register address.
- Several mask names contain repeated words because the field itself is named `MASK`, e.g. `...PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`; this is generated naming, but easy to misread.
- Fields with full-width masks like `0xFFFFFFFFL` and high-bit masks like `0x80000000L` should be handled with unsigned-width care in C expressions.
- This chunk starts and ends mid-file, so header guards, includes, generation metadata, and complete `BIFPLR0_COMMAND` definitions are not visible.

Study notes: read these symbols as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`. To extract a field, code typically masks then shifts. To set a field, code typically shifts the value into position and applies the mask. The visible EPF5/EPF6 repetition suggests a generated register schema where each endpoint function exposes the same PCI/PCIe capability structure.
