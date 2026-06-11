## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO register bitfield header. It defines `#define` constants for shift positions and masks for PCI/PCIe configuration-space registers associated with SR-IOV virtual functions `VF8`, `VF9`, `VF10`, and the beginning of `VF11` under `BIF_CFG_DEV0_EPF0`.

Important symbols are all macro-only register field definitions, following the pattern:

- `BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>_MASK`

Visible register groups include standard PCI config fields such as `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BAR fields, adapter/subsystem IDs, interrupt line/pin, and capability pointers. PCIe capability coverage includes `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.

Interrupt capability definitions are present for MSI and MSI-X: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending fields, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`. Extended capability definitions include vendor-specific capability headers, Advanced Error Reporting fields, ATS fields, and ARI fields.

Dependencies are purely preprocessor-level: this chunk introduces constants and does not include functions, types, includes, or runtime logic. Consumers are expected to combine these masks/shifts with register read/write helpers elsewhere in the AMD DRM driver. The visible constants encode ABI-relevant hardware layout: changing masks or shifts would alter how driver code interprets or programs PCIe config registers.

Integration role: this header is likely consumed by NBIO/PCIe/SR-IOV code paths that need symbolic access to per-VF PCI config register fields. The repetition across `VF8` through `VF11` indicates each virtual function has an equivalent register map with VF-specific macro prefixes.

Risks and maintenance notes:

- The file is highly repetitive and likely generated; manual edits are error-prone.
- A typo in a mask or shift silently corrupts hardware register interpretation.
- Some macro names contain doubled semantic suffixes such as `..._MASK_MASK`, because the field itself is named `*_MASK`; this is intentional naming-pattern fallout, not necessarily a bug.
- The chunk starts mid-definition and ends mid-`VF11_LINK_CAP2`, so the visible file portion is incomplete.
- Hex constants use `L` suffixes and include both 16-bit and 32-bit masks; consumers should use appropriately sized integer types when composing values.

Study notes: read these macros as a hardware schema, not as executable code. For a field value, mask first, shift afterward when extracting; shift first, then mask when composing. The repeated VF blocks are useful for comparing register layout consistency across virtual functions.
