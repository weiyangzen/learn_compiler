## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a partial view of a large AMD DRM ASIC register bitfield header for NBIO 7.4. It defines C preprocessor constants for register field shifts and masks, using the pattern:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`

The visible content covers PCIe configuration-space style fields for `BIF_CFG_DEV0_EPF0` virtual functions, mainly `VF1`, `VF2`, `VF3`, and the beginning of `VF4`; it also includes the tail of `VF0`. Each VF block repeats the same register layout with only the VF index changed.

Important symbols include masks/shifts for:

- PCI identity/config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class/subclass/interface fields, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- MSI/MSI-X fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending registers, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA`.
- PCIe vendor-specific and advanced error reporting capability fields: `PCIE_VENDOR_SPECIFIC_*`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, header/TLP prefix logs.
- ATS/ARI enhanced capability fields: `PCIE_ATS_*` and `PCIE_ARI_*`.

Dependencies are purely preprocessor-level: this chunk declares constants only and contains no includes, functions, types, or executable logic. Consumers are expected to combine these masks/shifts with register reads/writes elsewhere in the AMDGPU driver. The `L` suffix marks constants as long integer literals, which matters for C expression typing when used in bit operations.

Integration role: this header acts as the hardware register contract for NBIO PCIe configuration decode fields. Driver code can use these definitions to extract, set, clear, or compare specific bits without hard-coding numeric bit positions. The repeated VF blocks suggest support for SR-IOV-style virtual-function register access or decoding, but only the visible names establish the VF-specific mapping.

Risks and caveats:

- The chunk begins mid-token/definition (`1000000L`) and ends mid-block, so it is not independently parseable as shown.
- The file is likely generated or hardware-spec-derived; manual edits risk desynchronizing masks from silicon documentation.
- Repeated VF blocks create high copy/paste surface area. A wrong VF index or stale duplicate value would be hard to detect by inspection.
- Several fields are named `RESERVED`; using those masks for writes could unintentionally touch reserved hardware bits if consumers are careless.
- Mask names such as `..._MASK__FIELD_MASK_MASK` are awkward but systematic; tooling must preserve exact macro names.

Study notes: read this as a register map, not as normal program logic. For any field, the `__SHIFT` gives the starting bit and the `_MASK` gives the occupied bits. Multi-bit fields such as `LINK_WIDTH_MASK 0x000003F0L` or `MAX_READ_REQUEST_SIZE_MASK 0x7000L` require masking then shifting. Single-bit controls such as `INITIATE_FLR_MASK 0x8000L`, `MSIX_EN_MASK 0x8000L`, or `ATC_ENABLE_MASK 0x8000L` can be tested directly after masking.
