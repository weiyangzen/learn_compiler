## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated AMDGPU NBIO register bitfield header. It defines C preprocessor constants for register field shifts and masks, focused on PCI/PCIe configuration-space blocks for `BIF_CFG_DEV0_EPF2_0`, `BIF_CFG_DEV0_EPF3_0`, and the start of `BIF_CFG_DEV0_EPF4_0`.

Important symbols are all `#define` pairs of the form:

- `...__FIELD__SHIFT`: bit offset for a field.
- `...__FIELD_MASK`: bit mask for that field.

The visible blocks cover standard PCI config header fields, PCIe capabilities, power management, MSI/MSI-X, vendor-specific extended capabilities, Advanced Error Reporting, BAR sizing/control, power budgeting, Dynamic Power Allocation, ACS, PASID, and ARI. Examples include `COMMAND`, `STATUS`, `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_STATUS`, `DEVICE_CAP2`, `MSI_MSG_CNTL`, `MSIX_MSG_CNTL`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_CORR_ERR_STATUS`, `PCIE_BAR*_CNTL`, `PCIE_ACS_CNTL`, and `PCIE_PASID_CNTL`.

The file has no functions, types, includes, or executable logic in this chunk. Its dependency is the surrounding AMDGPU register access code that consumes these macros to compose, extract, or test register fields. The naming suggests this header pairs with address-definition headers for NBIO 7.7.0; this file supplies only masks and shifts, not register offsets.

Integration role: this is ABI/hardware-interface source. Driver code can use these constants to read and write GPU PCIe/NBIO configuration registers without hardcoding bit positions. Because many EPF blocks repeat nearly identical layouts, the header supports multiple endpoint functions with distinct macro prefixes while preserving the same field definitions.

Risks: mistakes in these constants can cause silent hardware misconfiguration, especially for PCIe link control, FLR, MSI/MSI-X, BAR sizing, ACS/PASID/ARI, and AER masking/severity. The repeated generated structure is easy to diff poorly; copy/paste or generator errors may affect only one EPF prefix. Masks use `L` suffixes and assume callers use sufficiently wide integer types for 32-bit fields.

Study notes: treat this as generated register metadata, not hand-authored logic. To understand actual behavior, look for call sites using these exact prefixes or generic AMDGPU macros that combine `*_MASK` and `*_SHIFT`. The visible pattern shows EPF3 and EPF4 largely mirror EPF2, so differences between prefixes are more important than the repeated common PCIe field names.
