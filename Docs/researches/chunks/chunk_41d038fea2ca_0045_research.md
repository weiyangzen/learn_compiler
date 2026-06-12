# Chunk Research: chunk_41d038fea2ca_0045

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 107429-109888

## Scope

This chunk is part of a generated AMD NBIO 7.0 register field mask header. It contains C preprocessor definitions only; there are no functions, structs, inline helpers, branches, loops, allocations, or runtime side effects in this line range.

The exposed API is the register-field macro convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a named hardware register field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.

These macros are meant to be paired with the matching NBIO register address/default headers and consumed by AMDGPU code that reads, writes, packs, or tests PCIe/NBIO configuration-space fields.

## Visible Register Groups

### Tail of `BIF_CFG_DEV0_EPF2_2`, lines 107429-108175

The chunk starts in the middle of `BIF_CFG_DEV0_EPF2_2_PMI_STATUS_CNTL`: the visible lines include masks for `NO_SOFT_RESET`, `PME_EN`, `DATA_SELECT`, `DATA_SCALE`, `PME_STATUS`, `B2_B3_SUPPORT`, `BUS_PWR_EN`, and `PMI_DATA`, while the corresponding shifts and `POWER_STATE_MASK` are immediately before this chunk.

After that boundary, the EPF2 block defines field shifts and masks for standard and extended PCI configuration capabilities:

- PCI capability list and PCI Express capability fields: `SBRN`, `FLADJ`, `DBESL_DBESLD`, `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS`.
- PCIe 2 capability/control/status fields: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, plus empty slot capability/control/status second-generation placeholders.
- MSI and MSI-X capability fields: capability list IDs/next pointers, MSI message control/address/data/mask/pending fields, 64-bit variants, MSI-X table and PBA fields.
- SATA capability and indexed-data-port fields: `SATA_CAP_0`, `SATA_CAP_1`, `SATA_IDP_INDEX`, and `SATA_IDP_DATA`.
- Vendor-specific and advanced error reporting fields: vendor-specific enhanced capability headers/data, AER enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- PCIe BAR enhanced capability fields: BAR capability/control pairs for BAR1 through BAR6, including supported size, index, total number, and configured size.
- Power management extensions: power budget capability list, data select/data/capability, dynamic power allocation capability/status/control, DPA substate power allocation registers 0 through 7, ACS capability/control, and ARI capability/control.

### Complete `BIF_CFG_DEV0_EPF3_2`, lines 108176-109091

Line 108176 begins address block `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`. The visible EPF3 block is structurally complete in this chunk, covering a full endpoint-function PCI configuration image:

- Base PCI header fields: vendor/device IDs, command/status, revision and class code bytes, cache line, latency, header type, BIST, base address registers 1 through 6, adapter ID, ROM base, capability pointer, interrupt line/pin, and min/max latency.
- Vendor and power-management capabilities: vendor capability list, adapter ID write view, PMI capability list, PMI capability, and PMI status/control.
- PCIe capability set: PCIe capability list/header, device/link capability, control, and status registers, including second-generation capability/control/status registers.
- MSI/MSI-X, SATA, vendor-specific, AER, BAR, power-budget, DPA, ACS, and ARI capability groups with the same field families as EPF2.

This repetition indicates the file is encoding near-identical PCIe configuration layouts for multiple endpoint functions. The macro prefix identifies the endpoint function, while the field names preserve PCIe capability semantics.

### Partial `BIF_CFG_DEV0_EPF4_2`, lines 109092-109888

Line 109092 begins address block `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`. The visible EPF4 section covers the start of another endpoint-function PCI configuration block:

- Base PCI header and capability fields through vendor/power management.
- PCIe capability, device/link capability/control/status, and second-generation PCIe control/status definitions.
- MSI/MSI-X, SATA, vendor-specific, AER, header log, TLP prefix log, BAR enhanced capability, BAR1 through BAR6 capability/control, and power budget enhanced capability/data-select/data fields.

The chunk ends inside `BIF_CFG_DEV0_EPF4_2_PCIE_PWR_BUDGET_DATA`. It includes shifts for `BASE_POWER`, `DATA_SCALE`, `PM_SUB_STATE`, `PM_STATE`, `TYPE`, and `POWER_RAIL`, and masks through `TYPE_MASK`. `POWER_RAIL_MASK` appears immediately after the requested range.

## Control Flow

There is no executable control flow in this chunk. The effective control flow is external: driver code includes this generated header and uses the constants in register access paths, typically with read/modify/write helpers or bitfield extraction/packing idioms.

Within the file, ordering is declarative. Each register comment is followed by one or more `#define` entries for shifts and masks. The address-block comments mark generated hardware map sections rather than C scopes.

## State

The represented state is hardware/PCI configuration state, not software-owned memory state:

- Identity and enumeration state: vendor/device IDs, class code, revision, header type, capability pointers, BAR layout, ROM base address, and interrupt routing.
- Command/control state: PCI command bits, bus-mastering/memory-space enables, parity/SERR controls, power state controls, MSI/MSI-X enables, PCIe device/link controls, DPA controls, ACS controls, and ARI controls.
- Status and fault state: PCI status bits, device/link status, power-management status, AER uncorrectable/correctable error status, DPA status, and MSI pending bits.
- Capability-description state: PCIe device/link capabilities, BAR size support, power budget descriptors, DPA latency/power allocation data, ACS capability, and ARI capability.
- Log state: AER TLP header log and TLP prefix log registers expose full-width captured packet data fields.

The macros do not encode access semantics such as read-only, write-one-to-clear, sticky, hardware-owned, or reset-default behavior. Those meanings must come from the hardware spec, the matching default/offset headers, and call-site logic.

## Dependencies

- This header depends only on the C preprocessor and the outer include guard defined elsewhere in `nbio_7_0_sh_mask.h`.
- The field masks/shifts are normally paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` for register addresses and `nbio_7_0_default.h` for reset/default values.
- Runtime consumers are outside this chunk in AMDGPU/NBIO/PCIe code paths that program NBIO PCI configuration registers through SMN/MMIO accessors.
- The field names mirror PCI/PCIe capability concepts, so external interpretation depends on PCI Express capability definitions and AMD NBIO 7.0 hardware documentation.

## Risks

- This is generated hardware contract data. Editing a shift or mask can compile cleanly while causing incorrect register programming, broken PCIe enumeration, bad interrupt setup, or misreported capabilities.
- Chunk boundaries split register definitions. Processing this range alone gives incomplete definitions for `BIF_CFG_DEV0_EPF2_2_PMI_STATUS_CNTL` at the start and `BIF_CFG_DEV0_EPF4_2_PCIE_PWR_BUDGET_DATA` at the end.
- Several fields use high bits and `L`-suffixed constants, including full-width `0xFFFFFFFFL` logs and masks with bit 31 set. Consumers should preserve unsigned register-sized arithmetic and existing kernel bitfield patterns.
- Status, mask, severity, and control registers share similar names. Confusing AER status fields with AER mask/severity fields can alter error reporting behavior rather than merely observe it.
- PCIe capability fields are repeated across endpoint functions. Copy/paste or generated-prefix mistakes could configure the wrong endpoint function even when the field layout is otherwise valid.
- MSI/MSI-X, BAR, ACS, ARI, DPA, and power-budget fields affect interrupt routing, resource sizing, peer-to-peer isolation/forwarding, function grouping, and power management. Writes require correct hardware sequencing and function context.

## Unresolved Cross-Chunk References

- Lines before 107429 contain the `//BIF_CFG_DEV0_EPF2_2_PMI_STATUS_CNTL` comment, all shift definitions for that register, and `POWER_STATE_MASK`.
- Lines after 109888 contain `BIF_CFG_DEV0_EPF4_2_PCIE_PWR_BUDGET_DATA__POWER_RAIL_MASK` and the rest of the EPF4 DPA, ACS, and ARI capability definitions.
- Earlier chunks contain the beginning of the `BIF_CFG_DEV0_EPF2_2` endpoint-function block, including the base PCI header and earlier power-management capability fields.
- Later chunks continue EPF4 and likely subsequent endpoint-function/register blocks.
- Register addresses and defaults are not in this file chunk; they must be resolved from the matching NBIO 7.0 offset/default headers.
- The actual runtime paths that consume these macros are outside this generated mask header.
