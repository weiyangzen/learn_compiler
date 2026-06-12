# Chunk Research: chunk_e9da0a8980b9_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`  
Line range: 12213-14630

## Scope and Role

This chunk is part of a generated AMDGPU NBIO 7.2.0 register offset header. It does not define executable control flow, structs, or functions. Its public surface is a set of C preprocessor constants used by AMDGPU register-access code to address PCIe/NBIO configuration-space registers.

Within this line range there are 2,398 `#define` entries: 1,199 register offset macros and 1,199 matching `_BASE_IDX` macros. Every visible `_BASE_IDX` value is `5`, tying these offsets to the same register base index used elsewhere by AMDGPU register access helpers.

## Address Blocks Covered

The chunk begins in the middle of the preceding `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp` block. Visible `DEV1_EPF1` entries cover PCIe capability, MSI/MSI-X, AER, BAR, power budget, DPA, ACS, PASID, ARI, and TPH steering-table offsets from `0x1241a` through `0x124fe` before the next block starts.

Complete and partial block boundaries visible in this chunk:

- Lines 12522-13088: `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, base address comment `0x10150000`, macros prefixed `regBIF_CFG_DEV2_EPF0_0_`.
- Lines 13090-13470: `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`, base address comment `0x10151000`, macros prefixed `regBIF_CFG_DEV2_EPF1_0_`.
- Lines 13472-13852: `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp`, base address comment `0x10152000`, macros prefixed `regBIF_CFG_DEV2_EPF2_0_`.
- Lines 13854-14400: `nbio_pcie0_bifplr0_cfgdecp`, base address comment `0x11100000`, macros prefixed `regBIFPLR0_0_`.
- Lines 14402-14630: start of `nbio_pcie0_bifplr1_cfgdecp`, base address comment `0x11101000`, macros prefixed `regBIFPLR1_0_`; this block continues beyond the requested range.

## APIs and Data Contract

The exported API is macro-only:

- Register offset macros such as `regBIF_CFG_DEV2_EPF0_0_VENDOR_ID`, `regBIFPLR0_0_PCIE_ROOT_ERR_STATUS`, and `regBIFPLR1_0_PCIE_LANE_10_EQUALIZATION_CNTL`.
- Companion base-index macros such as `regBIF_CFG_DEV2_EPF0_0_VENDOR_ID_BASE_IDX`, each mapping to integer `5`.
- Commented `addressBlock` and `base address` markers that document the hardware block represented by following macro prefixes but are not consumed by the C preprocessor.

The config endpoint blocks encode PCI/PCIe configuration-space capability layouts for device 2 endpoint functions 0, 1, and 2. Their offsets follow repeating PCI capability structure patterns:

- Standard PCI header fields: vendor/device IDs, command/status, revision/class, BARs, ROM base, capability pointer, and interrupt fields.
- Power-management and PCIe capabilities: `PMI_*`, `PCIE_CAP*`, `DEVICE_*`, `LINK_*`, and second-generation `*_CAP2`, `*_CNTL2`, `*_STATUS2`.
- Interrupt capabilities: MSI and MSI-X address/data/mask/pending/table/PBA registers.
- PCIe extended capabilities: vendor-specific, AER, BAR capabilities, power budget, DPA, ACS, PASID, ARI, TPH requester, and 64 TPH steering-table entries.

The `DEV2_EPF0` block additionally includes PCIe VC, LTR, secondary PCIe capability, lane equalization, 16 GT physical-layer capability, and per-lane margining offsets. `DEV2_EPF1` and `DEV2_EPF2` in this chunk are smaller endpoint-function maps and do not expose the same VC/LTR/16 GT/margining set in the visible range.

The `BIFPLR0` block represents a PCIe root-port/bridge-like layout. It includes bridge header registers, I/O and memory windows, root/slot controls, MSI and MSI mapping, vendor-specific capability registers, virtual-channel resources, device serial number, AER root error reporting, secondary link controls, ACS, multicast capability, L1 PM substate, DPC, RP PIO error registers, ESM capability registers, data-link feature registers, 16 GT PHY/equalization, per-lane margining, CCIX/ESM and 20/25 GT lane equalization, and CCIX transaction control.

The `BIFPLR1` block starts with the same root-port/bridge style as `BIFPLR0`. In the visible portion it reaches from standard bridge header and PCIe capability fields through AER/TLP prefix registers and the beginning of secondary capability lane equalization.

## Control Flow and State

There is no runtime control flow in this chunk. All values are compile-time constants.

The state represented here is hardware address state, not software-owned mutable state:

- Offset values identify registers relative to an AMDGPU register addressing domain.
- `_BASE_IDX` values select the register base index expected by AMDGPU address calculation macros or helpers.
- Multiple symbolic names intentionally share the same dword offset where PCI configuration fields occupy different bit ranges within the same register. Examples visible in this chunk include `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, MSI address/data overlays, `DPA_STATUS`/`DPA_CNTL`, ACS capability/control pairs, and many per-lane table entries.

## Dependencies and Consumers

This header depends only on the C preprocessor. It has no includes and no local type dependencies in this chunk.

Downstream dependencies are implicit:

- AMDGPU NBIO/PCIe code may include this header directly or through generated ASIC register bundles.
- Access helpers likely combine a `reg...` offset macro with its `reg..._BASE_IDX` companion to form MMIO/register-space addresses.
- Bitfield definitions for these registers are expected in matching `*_sh_mask.h` headers or adjacent generated files; this offset file alone cannot describe masks, shifts, reset values, or access permissions.

## Risks and Edge Cases

- Manual edits are high risk because macro names encode hardware topology. A single prefix, offset, or base-index mismatch can silently redirect register access to the wrong device/function or PCIe port.
- Shared offsets are expected and should not be de-duplicated. They usually represent separate fields inside one dword or aliases for 32-bit versus 64-bit capability layouts.
- The repeated endpoint-function blocks are similar but not identical. Consumers must not assume that `DEV2_EPF0`, `DEV2_EPF1`, and `DEV2_EPF2` expose every capability at the same completeness level.
- `BIFPLR0` and `BIFPLR1` offsets use large `0x400000`-style values rather than the smaller endpoint config offsets, so code must preserve the distinction between endpoint config-space decode blocks and PCIe port/root-port blocks.
- The chunk cuts through block boundaries at both ends. Any validation or regeneration process must consider the full file to avoid treating partial visible blocks as complete maps.

## Unresolved Cross-Chunk References

- The `DEV1_EPF1` block started before line 12213; its standard PCI header and early capability-list definitions are outside this chunk.
- The `BIFPLR1` block continues after line 14630; later lane equalization, ACS, multicast, L1 PM, DPC, ESM, 16 GT, margining, CCIX, or other root-port extended capability offsets may be defined in the following chunk.
- Header guards, file provenance comments, include ordering, and any adjacent ASIC-family register maps are outside this chunk.
- Bitfield mask/shift definitions and actual register access call sites are not visible here, so the precise read/write semantics of each offset remain unresolved for the per-file merge.
