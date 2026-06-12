# Chunk Research: chunk_bae7dfcb262f_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 56638-59061

## Scope

This chunk is part of a generated AMDGPU NBIO 2.3 ASIC register shift/mask header. It contains 2,142 `#define` constants and comment labels for PCI/PCIe configuration-space bit fields. There are no functions, structs, enums, inline helpers, includes, or executable statements in this line range.

The chunk starts in the middle of `BIF_CFG_DEV0_SWDS0_LINK_STATUS`: line 56638 is the second mask in that register group, while the matching `CURRENT_LINK_SPEED` shift/mask and all preceding shifts are immediately before the chunk. It ends in the middle of `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK`: lines 59060-59061 provide only the first two shift constants, with the remaining shifts and masks after the chunk.

## APIs and Exports

The only exported surface is the C preprocessor namespace. Callers include this header and use constants of the form:

- `<REGISTER>__<FIELD>__SHIFT` for bit positions.
- `<REGISTER>__<FIELD>_MASK` for bit masks.

The visible register groups cover three main address-block areas:

- `BIF_CFG_DEV0_SWDS0_*`: downstream/switch-device PCIe capability, slot, MSI/SSID, vendor-specific, virtual channel, AER, secondary PCIe, ACS, data-link feature, 16 GT PHY, and lane margining fields.
- `BIF_CFG_DEV0_EPF0_VF0_0_*`: virtual function 0 PCI configuration header, BARs, PCIe capability, MSI/MSI-X, vendor-specific, AER, TLP/header logs, ATS, and ARI fields.
- `BIF_CFG_DEV0_EPF0_VF1_0_*`: virtual function 1 PCI configuration header through early AER uncorrectable error status/mask fields.

Representative field families in this chunk include PCIe link capability/control/status fields, slot capability/control/status fields, MSI and MSI-X fields, advanced error reporting fields, virtual channel resource fields, data-link feature fields, ACS fields, and per-lane equalization/margining controls.

## Control Flow

There is no runtime control flow in this chunk. The practical flow is compile-time textual substitution: driver code elsewhere selects a register value, applies a mask, and shifts by the paired shift constant to extract or set a bit field. The layout is mechanically ordered by register comment labels and by address block.

The visible ordering is:

1. Continue `BIF_CFG_DEV0_SWDS0_LINK_STATUS` masks from the previous chunk.
2. Complete many `BIF_CFG_DEV0_SWDS0_*` PCIe capability blocks, including extended capability and per-lane blocks.
3. Begin `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp`, covering `BIF_CFG_DEV0_EPF0_VF0_0_*`.
4. Begin `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp`, covering `BIF_CFG_DEV0_EPF0_VF1_0_*`.
5. Stop inside the VF1 AER uncorrectable error mask register.

## State and Data Model

State is represented entirely as numeric constants mirroring hardware register bit layout. Most register groups define paired shift and mask constants for every field. Single-bit fields use one-bit masks, while multi-bit fields use contiguous masks such as link width, MSI count, capability `NEXT_PTR`, BAR address fields, lane error vectors, and VSEC length fields.

The data model is hardware-owned PCIe/NBIO configuration state. Examples visible in this chunk:

- Link state and policy: negotiated width, target speed, equalization status, 16 GT equalization control, autonomous speed/width controls.
- Hotplug and slot state: attention/power controls, presence detect, MRL sensor, data-link state change.
- Interrupt capability state: MSI enable/count/address/data/mask/pending and MSI-X table/PBA controls.
- Error state and policy: AER uncorrectable/correctable status, masks, severity, header logs, TLP prefix logs, lane error status.
- Virtualization state: EPF0 VF0/VF1 PCI config-space fields, including vendor/device IDs, BAR windows, command/status, PCIe/MSI/MSI-X/AER/ATS/ARI capabilities.

## Dependencies

This chunk depends on the surrounding generated header contract:

- Register address definitions for the same logical registers are expected in a companion offset header, not in this chunk.
- Consumers must know whether a field belongs to SWDS0, EPF0 VF0, or EPF0 VF1 from the macro prefix.
- Correct use depends on standard AMDGPU register access helpers elsewhere in the driver, typically combining an offset macro from another header with these shift/mask constants.
- The bit positions correspond to PCI/PCIe capability structures and AMD NBIO-specific address blocks; the chunk itself does not validate the specification.

## Risks

- Chunk boundary risk: both the first and last register groups are incomplete within this report's line range. Any merged per-file report must combine neighboring chunks to avoid treating partial registers as complete.
- Macro drift risk: these constants are generated hardware ABI data. Hand edits, stale generator input, or inconsistent regeneration can silently corrupt register programming and diagnostics.
- Prefix similarity risk: SWDS0, VF0, and VF1 blocks repeat many PCIe field names with only prefix changes. Copy/paste mistakes in consumers can compile while targeting the wrong function/address block.
- Mask/shift pairing risk: callers must pair a field's mask with the same field's shift. The header does not provide typed wrappers to prevent mismatches.
- Width risk: constants use `L` suffixes and include 32-bit masks such as `0xFFFFFFFFL`; consumers should use appropriately sized unsigned storage when combining, inverting, or shifting masks.
- Capability-chain risk: fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` are only bit definitions. The actual PCIe extended capability chain ordering and offsets are defined elsewhere.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV0_SWDS0_LINK_STATUS` begins before line 56638; the earlier chunk contains its `CURRENT_LINK_SPEED` mask and all shift constants.
- `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK` continues after line 59061; the next chunk contains the remaining shifts and all mask constants for that register.
- The full `BIF_CFG_DEV0_SWDS0_*` block likely begins before this chunk and may continue contextually into adjacent chunks through related address/offset definitions.
- VF0 and VF1 are one part of a repeated EPF0 virtual-function series; additional VF blocks are visible elsewhere in the file and are needed to understand the complete generated pattern.
- Companion offset/register-name headers are required to map these masks to concrete MMIO/config-space addresses.
