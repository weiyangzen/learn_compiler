## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is part of a generated AMDGPU NBIO 7.7.0 register field header. It defines C preprocessor constants for bit shifts and masks used to access PCI/PCIe configuration-space fields for NBIF/BIF root-complex devices, primarily `BIF_CFG_DEV0_RC0_*` and then `BIF_CFG_DEV1_RC0_*`.

Important symbol pattern: each register field has paired macros named `...__FIELD__SHIFT` and `...__FIELD_MASK`. These cover PCI command/status fields, class/revision/header/BIST, BAR and bridge window registers, power-management capability, PCIe capability registers, link/device/slot/root control and status, MSI capability, subsystem ID, vendor-specific enhanced capabilities, virtual channel resources, AER status/mask/severity/logging, ACS, data-link feature, 16GT PHY/equalization, and lane margining controls/status.

Dependencies are implicit: this header provides constants only and contains no functions, types, includes, or runtime logic in the visible chunk. It is intended to be included by AMD DRM kernel code that performs register read/modify/write operations, likely alongside address headers that define the corresponding register offsets.

Integration role: these macros are ABI/hardware-interface critical. Driver code can use them to pack, extract, mask, enable, or test individual hardware fields without hard-coded bit values. The repeated `DEV0_RC0` and `DEV1_RC0` blocks indicate duplicated register layouts for separate root-complex/device instances.

Risks: values must exactly match the ASIC register specification; an incorrect mask or shift could silently corrupt PCIe configuration, error reporting, link training, MSI setup, ACS isolation, or power-management behavior. The file appears machine-generated and highly repetitive, so manual edits are risky. The chunk starts mid-definition and ends truncated at `#d`, so this is only a partial view and cannot confirm header guards, includes, comments, generation metadata, or complete `DEV1` lane definitions.

Study notes: treat this as register-schema data, not algorithmic code. Useful landmarks are `DEVICE_CAP/CNTL/STATUS`, `LINK_CAP/CNTL/STATUS`, `DEVICE_CAP2/CNTL2`, `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_ACS_*`, and lane equalization/margining macros. When using these macros, combine masks with shifts consistently and preserve reserved bits during writes.
