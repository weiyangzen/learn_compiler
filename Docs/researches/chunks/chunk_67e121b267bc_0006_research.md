# Chunk Research: chunk_67e121b267bc_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 12292-14761

## Scope

This chunk is a generated NBIO 7.11.0 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are visible in this range.

The range defines 2,139 `#define` entries across 322 register comment blocks. The macro convention is the AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the field's low bit, and `REGISTER__FIELD_MASK` gives the packed mask. Consumers combine these field definitions with the matching register-address constants in `nbio_7_11_0_offset.h`.

## APIs And Data Defined

The exported API is a compile-time bitfield map for NBIO/BIF PCI configuration registers.

- The chunk starts inside the `BIF_CFG_DEV0_EPF4` PCIe extended capability area. It includes the tail of BAR6 control and then power-budget, dynamic power allocation, ACS, PASID, ARI, and reset-time-reporting fields.
- Full `addressBlock` sections are present for `nbio_nbif0_bif_cfg_dev2_epf3_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev2_epf4_bifcfgdecp`. Each section describes a PCI config-space function layout for `BIF_CFG_DEV2_EPF3` and `BIF_CFG_DEV2_EPF4`.
- The `DEV2_EPF3` and `DEV2_EPF4` blocks include standard PCI identity and header fields: vendor/device IDs, command/status, revision/class code, cache/latency/header/BIST, BAR1-BAR6, subsystem adapter IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency, and vendor capability list fields.
- The same full blocks include PCI power-management, PCIe capability, device/link capability and control/status, second-generation PCIe device/link capability and control/status, MSI, MSI-X, SATA capability/IDP registers, vendor-specific extended capabilities, advanced error reporting, BAR enhanced capability, power budgeting, DPA, ACS, PASID, ARI, and reset-time-reporting fields.
- The chunk ends in a partial `nbio_nbif0_bif_cfg_dev2_epf5_bifcfgdecp` section. Visible `BIF_CFG_DEV2_EPF5` fields cover identity/header/BAR/capability-pointer basics, power-management capability/status, PCIe capability, device capability/control/status, and the beginning of `LINK_CAP`.

The repeated `DEV2_EPF3`, `DEV2_EPF4`, and `DEV2_EPF5` layouts are part of the public macro surface. Even when field layouts match across endpoint functions, the function suffix in each macro name selects a distinct hardware configuration-space register.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow only indirectly through C code that tests, sets, clears, or decodes hardware register fields.

Typical consuming flow:

1. NBIO 7.11 implementation code includes `nbio_7_11_0_offset.h` for register addresses and `nbio_7_11_0_sh_mask.h` for field masks and shifts.
2. Driver code uses AMDGPU register helpers such as field-setting and field-getting macros, or direct mask/shift operations, to compose values for MMIO/config-space accesses.
3. Hardware state changes happen outside this header when those values are written to the matching BIF/NBIO registers.

The visible constants mostly describe PCI configuration-space semantics: command/status behavior, BAR sizing, PME and D-state fields, PCIe link/device negotiation fields, MSI/MSI-X tables, AER status/masks/severity, and extended capabilities such as ACS, PASID, ARI, DPA, and power budgeting.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable hardware state owned by NBIO/BIF:

- PCI command/status fields control or report I/O, memory, bus mastering, error response, interrupt-disable, capability-list presence, error status, and transaction-related state.
- Power-management fields encode D-state selection, PME enable/status, power data selection/scale, and capability bits such as D1/D2 support and auxiliary-current support.
- PCIe device and link fields describe max payload/read-request sizing, relaxed ordering, no-snoop, FLR initiation/capability, link speed/width, ASPM/power-management controls, retraining, common-clock, link bandwidth notification, DL active, and link training/status.
- MSI/MSI-X fields describe message control, message address/data, mask/pending bits, table offsets, PBA offsets, and BIR selectors.
- AER fields expose uncorrectable/correctable error status, mask, severity, first-error pointer, ECRC controls, multiple-header recording, and header/TLP-prefix log payloads.
- ACS, PASID, ARI, DPA, power-budget, and RTR fields describe optional PCIe extended-capability state used by enumeration, isolation, address-space tagging, power allocation, and reset timing.

Bad field data in this header would not corrupt memory locally, but it can cause consumers to program or interpret the wrong hardware bit. That can surface as PCI enumeration problems, broken interrupt delivery, incorrect power management, link training issues, or lost/misclassified PCIe error reporting.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` directly includes both `nbio/nbio_7_11_0_offset.h` and `nbio/nbio_7_11_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h` supplies the matching `reg...`/`cfg...` address and base-index constants. This chunk only supplies field positions and masks.
- Display resource files such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` include the matching NBIO offset header, but the field-mask header is directly included by the NBIO implementation file found in this search.
- Macro consumers depend on exact token names. Generated AMDGPU helpers commonly rely on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names matching the register names in the offset header.
- The hardware contract is ASIC-specific. Similar BIF config-space macro families appear in other NBIO generations, but values and available fields must be treated as NBIO 7.11.0 data.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently affect an unrelated PCI config-space field.
- Macro spelling is ABI-like for the driver source. Renaming a register or field macro can break token-pasting helpers and generated register programming code even if the numeric value is unchanged.
- Repeated endpoint-function blocks must stay aligned. `DEV2_EPF3` and `DEV2_EPF4` are full repeated layouts in this chunk; `DEV2_EPF5` begins the same pattern but continues past the chunk boundary.
- Several masks are full-width or large payload masks, including BAR/base-address, MSI address/data, AER header log, TLP prefix log, and vendor-specific scratch fields. Consumers must not assume every field is a small boolean.
- Some visible registers share the same underlying PCI config dword in the offset header, while this header splits their field names by logical register. Consumers need the matching offset definitions to know address aliasing.
- This is generated-style hardware data. Manual edits risk divergence from the upstream register database and from sibling offset headers.

## Unresolved Cross-Chunk References

- Lines before 12292 contain the start of the `BIF_CFG_DEV0_EPF4` block and earlier BAR capability/control definitions. This chunk begins at `BIF_CFG_DEV0_EPF4_PCIE_BAR6_CNTL`, so the full `DEV0_EPF4` capability sequence is outside the requested range.
- The `DEV2_EPF5` block starts at line 14500 but is incomplete here. Lines after 14761 continue `BIF_CFG_DEV2_EPF5_LINK_CAP` masks and then define `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, and the remaining extended-capability sections.
- The full header include guard, earlier NBIO register groups, later NBIO register groups, and closing `#endif` are outside this chunk.
- Absolute register addresses, config/MMIO access windows, and base-index data are outside this file in `nbio_7_11_0_offset.h`.
- Runtime use sites for these exact PCI config-space macros are not visible in this chunk. The local search found the NBIO 7.11 implementation including the header, but specific direct references to the large `BIF_CFG_DEV2_EPF3/4/5` macro families appear to be indirect, generated, or absent from the searched C files.
