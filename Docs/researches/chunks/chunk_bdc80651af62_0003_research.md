# Chunk Research: chunk_bdc80651af62_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 4982-7456

## Overview

This chunk is a generated AMDGPU NBIO 7.9.0 register shift/mask header segment. It contains preprocessor APIs only: `#define` constants for register field bit shifts and masks. There are no functions, structs, executable statements, runtime branches, or local variables.

Within the requested range there are 2109 `#define` entries: 1054 `__SHIFT` definitions and 1055 `_MASK` definitions. The extra mask is because the chunk starts at line 4982 with the mask half of `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4`, whose shift half is immediately before the chunk at line 4981.

## API Surface

The exported API is the macro namespace consumed by NBIO 7.9 code after including `nbio/nbio_7_9_0_sh_mask.h`. Direct include consumers found in this tree are:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c`
- `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`

The chunk defines field-access constants for these major register families:

- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD*SCH_DW*`: schedule descriptor dwords for UVD/VCN-like GPU IOV blocks. This chunk covers the tail of `UVD0SCH_DW4`, `UVD0SCH_DW5` through `UVD11SCH_DW8`, with each dword exposed as a full 32-bit `DWn` field using shift `0x0` and mask `0xFFFFFFFFL`.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_GFX*SCH_DW*`: schedule descriptor dwords for GFX GPU IOV blocks. This chunk covers `GFX0SCH_DW0` through `GFX7SCH_DW8`, again as full 32-bit dword fields.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_ENG*_INTR_ENABLE` and `*_INTR_STATUS`: bit assignments for GPU IOV engine interrupt enable/status registers. The fields cover command completion, self-recovered hang, FLR-needed hang, and VM busy transition events for engine lanes A0-A7 and B0-B11 as visible in this chunk. Comment-only labels for `ENGA_A8_15_*` appear without field definitions in this range.
- `BIF_CFG_DEV0_EPF1_*`: PCI/PCIe endpoint-function configuration-space field masks for device 0 EPF1, starting at the `aid_nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` address block. This includes standard PCI identity/configuration fields, BARs, power management, PCIe capability, MSI/MSI-X, vendor-specific enhanced capability, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, and ARI capability/control fields.
- `BIF_CFG_DEV0_RC0_*`: PCI/PCIe root-complex/bridge configuration-space field masks for device 0 RC0, starting at the `aid_nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` address block. This chunk covers standard bridge config fields, PM capability, PCIe capability, slot/root capability/control/status, PCIe capability 2/link 2 fields, and begins MSI fields through `MSI_MSG_ADDR_HI`.

The companion address offsets are not in this file; consumers normally pair these mask/shift macros with `cfg...` offset macros from the matching generated offset header, such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`.

## Control Flow

There is no runtime control flow in the chunk. Compile-time behavior is limited to macro substitution:

- A register field value can be extracted by masking with `*_MASK` and shifting by `*__SHIFT`.
- A register field value can be constructed by shifting into position and applying the corresponding mask.
- The `//REGISTER_NAME` comments group definitions by hardware register but do not affect compilation.

The only sequencing visible is the generated register order. The chunk transitions from GPU IOV vendor-specific schedule and interrupt definitions into EPF1 config-space definitions, then into RC0 config-space definitions.

## State Model

The header does not own state. It describes hardware state encoded in NBIO/PCIe registers:

- Full-dword schedule registers expose opaque 32-bit state through `DW0`-`DW8` fields.
- GPU IOV interrupt enable registers describe writable enable bits for per-engine event reporting.
- GPU IOV interrupt status registers describe per-engine event status bits.
- EPF1 config-space fields describe endpoint identity, command/status, BARs, capability lists, PCIe link/device capabilities, MSI/MSI-X setup, AER status/masks/severity, ACS/PASID/ARI, DPA, and power-budget state.
- RC0 config-space fields describe bridge/root-port state, including bus numbering, IO/memory windows, bridge control, slot/root controls, link training/status, and MSI address/control state.

The macros use `L`-suffixed hexadecimal constants. Most masks fit in 16 or 32 bits; full-width fields use `0xFFFFFFFFL`.

## Dependencies

This chunk depends on the broader generated-register convention used throughout AMDGPU:

- Naming convention: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Offset/header pairing: these masks are meaningful only when combined with matching register offsets from `nbio_7_9_0_offset.h` or equivalent address accessors.
- Register-access helpers in AMDGPU are expected to know whether a given config-space register is 8, 16, or 32 bits wide. The mask header does not encode access width beyond the mask shape.
- PCI/PCIe architectural semantics are external: fields such as MSI, AER, ACS, PASID, ARI, DPA, slot/root controls, link status, and bridge windows follow PCIe register definitions, but this chunk only supplies bit positions.

The file-level include guard and copyright/header are outside this chunk; this slice assumes the surrounding header remains syntactically intact.

## Risks and Edge Cases

- Boundary split at start: line 4982 contains `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4__DW4_MASK`, but its matching `__SHIFT` definition is at line 4981 outside the chunk. Any per-chunk tooling that expects shift/mask pairs wholly inside the slice will see one unmatched mask.
- Boundary split at end: line 7456 ends with `BIF_CFG_DEV0_RC0_MSI_MSG_ADDR_HI__MSI_MSG_ADDR_HI_MASK`; the next RC0 MSI data and later capability fields continue after this chunk. A merged report must preserve that RC0 MSI definitions continue beyond line 7456.
- Comment-only register labels: `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_ENGA_A8_15_INTR_ENABLE` and `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_ENGA_A8_15_INTR_STATUS` appear as comments without corresponding shift/mask defines in this chunk, while B0-B11 and A0-A7 definitions are present. This may be intentional hardware-generation output, but consumers should not assume fields exist for every comment label.
- Duplicate address-block names appear elsewhere in the same generated file: `aid_nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` and `aid_nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` occur again later in the file. This chunk alone does not establish whether the later occurrences represent another instance, generated aliasing, or repeated bank definitions.
- Several PCIe error-mask registers have mechanically generated names ending in `_MASK_MASK` because the field name itself ends with `MASK`. This is expected for this style but can confuse ad hoc string processing.
- Full-width masks using `0xFFFFFFFFL` should be handled with unsigned-aware register code. On platforms where `long` width/sign behavior matters, downstream code should avoid signed comparisons or sign-extending intermediate values.

## Unresolved Cross-Chunk References

- Lines before 4982 define the earlier GPU IOV schedule fields, including the missing `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4__DW4__SHIFT` and the preceding offset fields that describe where UVD/GFX schedule blocks reside.
- Lines after 7456 continue the RC0 MSI block with message data/ext-data fields and likely additional RC0 enhanced capabilities.
- Later chunks are needed to resolve why EPF1 and RC address-block labels repeat later in this generated header and whether repeated names are separate hardware instances, aliases, or generator duplication.
- Source users in `nbio_v7_9.c` and `amdgpu_ras_nbio_v7_9.c` determine which of these many field macros are actually read or written at runtime; this chunk only exposes the constants.
