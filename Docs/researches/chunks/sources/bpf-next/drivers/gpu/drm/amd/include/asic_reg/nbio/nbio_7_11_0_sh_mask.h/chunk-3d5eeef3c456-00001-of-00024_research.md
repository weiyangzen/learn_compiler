## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is a generated-style AMDGPU register field header for NBIO 7.11.0. It defines C preprocessor constants for bit shifts and masks, not executable logic. The visible content is guarded by `_nbio_7_11_0_SH_MASK_HEADER` and is organized by hardware `addressBlock` comments, mainly NB/NBIO PCI configuration and BIF root-complex configuration blocks.

Important symbols are the `*_SHIFT` and `*_MASK` macros. The naming convention is:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`

Visible register groups include `NB_VENDOR_ID`, `NB_DEVICE_ID`, `NB_COMMAND`, `NB_STATUS`, scratch registers, `NB_PCI_CTRL`, `NB_PCI_ARB`, and repeated `BIF_CFG_DEV0_RC_*` / `BIF_CFG_DEV1_RC_*` PCIe root-complex definitions. The BIF sections cover PCI config-space fields, bridge windows, power management capability, PCIe capability, MSI, SSID, vendor-specific capabilities, VC resources, AER error reporting, ACS, data-link feature, 16GT equalization, lane margining, and reset-time reporting. Lane-oriented definitions are repeated for lanes 0-15 for 8GT equalization, 16GT equalization, and margining control/status.

Dependencies are purely preprocessor-level: consumers must include this header alongside matching register address definitions, likely from the same `asic_reg/nbio` family. This file does not define register offsets, structs, helper functions, or accessors; it supplies constants used by AMDGPU code to extract, set, or test bitfields after MMIO/config-space reads.

Its integration role is ABI/hardware-description support inside the AMD DRM driver. These masks encode hardware register layout, so correctness matters for low-level PCIe/NBIO setup, diagnostics, error handling, and feature negotiation. The repeated `DEV0`/`DEV1` macro families suggest multiple root-complex/device configuration instances with nearly identical layouts.

Risks are mostly data-definition risks: a wrong mask or shift can silently read or write the wrong hardware bit. Many masks use `L`-suffixed constants, including full-width `0xFFFFFFFFL`; consumers should ensure types are wide enough and avoid signedness surprises in shifts or complements. Reserved fields are explicitly exposed in some registers, but writing reserved bits is usually unsafe unless callers preserve register values carefully. The chunk ends mid-definition at `BIF_CFG_DEV1_RC_PCIE_VC0_RESOURCE_CNTL__PORT_ARB_SELECT_`, so this is not a complete view of the header.

Study notes: read this as a hardware map, not as algorithmic code. Pair each `*_MASK` with its matching `*_SHIFT` when decoding fields, and look for companion address headers or AMDGPU register access helpers to see how these macros are applied. The PCIe capability and AER sections are especially useful for understanding how the driver models link speed/width, equalization, MSI, ACS, and error reporting for NBIO 7.11.0.
