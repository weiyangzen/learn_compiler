## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.2.0 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for PCIe configuration-space capabilities under `BIF_CFG_DEV2_EPF0_1_*` and `BIF_CFG_DEV2_EPF1_1_*`. The visible slice starts mid-definition and ends mid-line, so it is only a partial view of the header.

Important symbol patterns:

- Every field is represented as paired macros:
  - `...__FIELD__SHIFT`
  - `...__FIELD_MASK`
- Masks use integer hex literals with `L` suffix, commonly 16-bit or 32-bit fields.
- Register groups are introduced by comments such as `//BIF_CFG_DEV2_EPF1_1_DEVICE_CNTL`.
- A visible address block transition appears at `// addressBlock: nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`, after which macros switch from `EPF0` to `EPF1`.

Major visible register/capability areas:

- PCIe AER:
  - `PCIE_UNCORR_ERR_STATUS`
  - `PCIE_UNCORR_ERR_MASK`
  - `PCIE_UNCORR_ERR_SEVERITY`
  - `PCIE_CORR_ERR_STATUS`
  - `PCIE_CORR_ERR_MASK`
  - `PCIE_ADV_ERR_CAP_CNTL`
  - Header and TLP prefix logs: `PCIE_HDR_LOG0..3`, `PCIE_TLP_PREFIX_LOG0..3`
- PCIe BAR enhanced capability:
  - `PCIE_BAR_ENH_CAP_LIST`
  - `PCIE_BAR1_CAP` through `PCIE_BAR6_CAP`
  - `PCIE_BAR1_CNTL` through `PCIE_BAR6_CNTL`
- Power and DPA:
  - `PCIE_PWR_BUDGET_*`
  - `PCIE_DPA_*`
  - `PCIE_DPA_SUBSTATE_PWR_ALLOC_0..7`
- Link/equalization/margining:
  - `PCIE_LINK_CNTL3`
  - `PCIE_LANE_ERROR_STATUS`
  - `PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15
  - 16 GT equivalents such as `LINK_STATUS_16GT` and `LANE_0_EQUALIZATION_CNTL_16GT`
  - `PCIE_MARGINING_*` and `LANE_0_MARGINING_LANE_*` through lane 15
- PCIe security/virtualization/ordering features:
  - `PCIE_ACS_*`
  - `PCIE_PASID_*`
  - `PCIE_ARI_*`
  - `PCIE_LTR_*`
  - `PCIE_TPH_REQR_*` and `PCIE_TPH_ST_TABLE_*`
- EPF1 standard PCI config capability fields:
  - `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`
  - class/revision/header/BIST/BAR/subsystem/interrupt fields
  - `PMI_*`, `PCIE_CAP*`, `DEVICE_CAP*`, `DEVICE_CNTL*`, `LINK_CAP*`, `LINK_CNTL*`, `LINK_STATUS*`
  - MSI/MSI-X fields, including message address/data, masks, pending bits, table, and PBA.

Dependencies are implicit: this header provides raw preprocessor constants and does not include functions, structs, or includes in the visible chunk. It is intended to be consumed by AMDGPU/NBIO register access code that reads or writes MMIO/config-space values and extracts fields with masks and shifts.

Integration role: these macros are ABI-adjacent hardware register definitions. Callers can use them to compose register values, decode PCIe capability state, enable/disable features, inspect AER status, configure BAR sizing, link training/equalization behavior, MSI/MSI-X state, ACS/PASID/ARI behavior, and power-related capabilities for AMD NBIO hardware.

Risks:

- Because this is pure register metadata, an incorrect mask or shift can silently corrupt hardware programming.
- Many fields are duplicated across `EPF0` and `EPF1`; copy/paste or generator drift would be hard to notice by inspection.
- Some names appear misspelled but likely mirror hardware specs, e.g. `SUPPORED`; renaming would break users.
- The chunk begins and ends in the middle of the file, so include guards, related address macros, and complete TPH table definitions are not visible.
- Width matters: some masks are 8/16-bit-looking values while others are full 32-bit; callers must not assume a uniform register width from the macro name alone.

Study notes:

- Read macro names from right to left: register group, field name, then whether the macro is a shift or mask.
- A typical extraction pattern would be `(value & FIELD_MASK) >> FIELD_SHIFT`.
- The `EPF0` and `EPF1` sections are structurally similar; compare corresponding prefixes when tracing multi-function PCIe behavior.
- Capability list macros consistently expose `CAP_ID`, `CAP_VER`, and `NEXT_PTR`, useful for understanding extended capability chaining.
- Lane-related blocks are mechanically repeated per lane, so defects or changes should be checked across all lane indices, not just one instance.
