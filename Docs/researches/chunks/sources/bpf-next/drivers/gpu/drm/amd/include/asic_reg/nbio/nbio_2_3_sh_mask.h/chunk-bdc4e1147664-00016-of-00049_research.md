## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

Partial generated AMDGPU NBIO register bitfield header. This chunk defines `#define` constants for shift positions and masks for PCIe/BIF configuration-space fields, primarily for virtual functions `VF11`, `VF12`, `VF13`, and truncated start of `VF14`.

Important symbols are all macro constants following the pattern:

- `BIF_CFG_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>_MASK`

Visible register groups include standard PCI/PCIe config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST fields, BARs, ROM base, capability pointers, PCIe capability/control/status blocks, MSI/MSI-X capability registers, vendor-specific extended capability registers, AER status/mask/severity/header-log/TLP-prefix-log registers, ATS capability/control, and ARI capability/control.

Dependencies are purely preprocessor-level: this header contributes constants consumed by C code elsewhere, but the chunk itself has no includes, functions, structs, or executable logic visible. The `L` suffix on masks makes these long integer constants, and users must combine masks with shifts consistently when extracting or composing register values.

Integration role is hardware ABI description for AMD NBIO 2.3 register programming. Driver code can use these definitions to read/write PCIe virtual-function configuration registers without hardcoding bit positions. The repeated `VF11`/`VF12`/`VF13`/`VF14` blocks indicate per-VF replicated register layouts.

Risks and caveats:

- This is a partial chunk: it begins mid-definition and ends truncated at `#d`, so file completeness and surrounding guards cannot be assessed here.
- The content is highly repetitive and likely generated; manual edits risk introducing silent mask/shift mismatches across VFs.
- Similar names such as `..._MASK__SHIFT` and `..._MASK_MASK` are easy to misuse.
- Several full-width masks such as `0xFFFFFFFFL` require care with signedness and width when used in expressions.
- Reserved fields such as `DEVICE_STATUS2__RESERVED` and names like `DRS_SUPPORTEDRESERVED` should be treated as hardware-spec-defined, not semantic documentation.

Study notes: read this as a register map, not algorithmic code. Compare corresponding fields across VF blocks to verify replication, and trace actual usage in driver code by searching for a concrete macro prefix such as `BIF_CFG_DEV0_EPF0_VF12_DEVICE_CNTL__INITIATE_FLR_MASK` or broader register names like `PCIE_UNCORR_ERR_STATUS`.
