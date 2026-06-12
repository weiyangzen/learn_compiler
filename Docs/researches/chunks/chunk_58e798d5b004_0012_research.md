# Chunk Research: chunk_58e798d5b004_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 26656-29011

## Scope

This chunk is part of a generated AMD GPU NBIO 7.7.0 register-offset header. It contains only C preprocessor definitions and address-block comments; there are no functions, structs, enums, executable statements, or include directives in this line range.

The chunk exports 2,324 `#define` lines: 1,162 register offset constants and 1,162 matching `_BASE_IDX` constants. Every visible `_BASE_IDX` value is `5`, indicating that all visible registers are expected to be accessed through the same register base index by downstream AMDGPU register access helpers.

## Visible API Surface

The public API of this chunk is the set of `regBIF_CFG_*` macro names and their literal offsets. Consumers include this header to refer to hardware registers by symbolic name rather than hard-coded numeric addresses.

Visible macro families:

- `regBIF_CFG_DEV0_EPF2_1_*`: lines 26656-26755, tail of the device 0 endpoint function 2 block.
- `regBIF_CFG_DEV0_EPF3_1_*`: lines 26760-27011, full device 0 endpoint function 3 block.
- `regBIF_CFG_DEV0_EPF4_1_*`: lines 27016-27267, full device 0 endpoint function 4 block.
- `regBIF_CFG_DEV0_EPF5_1_*`: lines 27272-27523, full device 0 endpoint function 5 block.
- `regBIF_CFG_DEV0_EPF6_1_*`: lines 27528-27779, full device 0 endpoint function 6 block.
- `regBIF_CFG_DEV0_EPF7_1_*`: lines 27784-28035, full device 0 endpoint function 7 block.
- `regBIF_CFG_DEV1_EPF0_1_*`: lines 28040-28477, full device 1 endpoint function 0 block.
- `regBIF_CFG_DEV1_EPF1_1_*`: lines 28482-28733, full device 1 endpoint function 1 block.
- `regBIF_CFG_DEV2_EPF0_1_*`: lines 28738-29011, start and middle of the device 2 endpoint function 0 block.

Address-block comments visible in this chunk map the macro groups to generated hardware blocks and base addresses:

- `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, base `0xfffe12103000`.
- `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`, base `0xfffe12104000`.
- `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`, base `0xfffe12105000`.
- `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`, base `0xfffe12106000`.
- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, base `0xfffe12107000`.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, base `0xfffe12300000`.
- `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, base `0xfffe12301000`.
- `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, base `0xfffe12500000`.

The first visible `DEV0_EPF2` entries do not have their address-block header in this chunk because the chunk starts after that block began.

## Register Content Pattern

Most complete endpoint-function blocks follow the same PCI/PCIe configuration-space pattern:

- PCI identity and command/status registers: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class-code fields, cache/latency/header/BIST fields.
- BAR and ROM/register pointer fields: `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ROM_BASE_ADDR`, `CAP_PTR`.
- Interrupt and adapter fields: `INTERRUPT_LINE`, `INTERRUPT_PIN`, `MIN_GRANT`, `MAX_LATENCY`, `ADAPTER_ID`, and `ADAPTER_ID_W`.
- Power-management capability registers: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
- PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- MSI and MSI-X capability registers: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data/mask/pending variants, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA`.
- PCIe vendor-specific, virtual-channel, AER, TLP prefix, BAR enhanced capability, power-budget, DPA, ACS, PASID, and ARI registers where supported by the specific endpoint function.

Some endpoint functions expose variant subsets. For example, the visible `DEV0_EPF2` tail contains only the later PCIe error-reporting, BAR, power-budget, DPA, ACS, PASID, and ARI capability definitions. `DEV1_EPF0` is larger than the repeated 252-line endpoint-function blocks and includes additional secondary PCIe capability and lane-equalization definitions. `DEV2_EPF0` begins as a full block and reaches lane equalization definitions by the end of this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only flow-like structure is generated ordering:

1. Continue the prior `DEV0_EPF2` register block.
2. Emit complete `DEV0_EPF3` through `DEV0_EPF7` endpoint-function register blocks in ascending endpoint-function order.
3. Emit complete `DEV1_EPF0` and `DEV1_EPF1` endpoint-function register blocks.
4. Start `DEV2_EPF0` and stop mid-block at `PCIE_LANE_12_EQUALIZATION_CNTL`.

Downstream control flow is external to this file: driver code chooses these macros when it reads or writes NBIO/PCIe configuration registers.

## State and Data Model

The state represented here is static hardware register metadata:

- Macro names encode device number, endpoint-function number, NBIO instance suffix `_1`, and logical register name.
- Macro values encode register offsets in the generated AMD address namespace, such as `0x3fff80800c00` for `DEV0_EPF3` and `0x3fff80900000` for `DEV2_EPF0`.
- Matching `_BASE_IDX` macros encode the register base index used by AMDGPU register access helpers; all visible ones are `5`.
- Multiple logical fields can share the same offset when they occupy different fields of the same config dword. Examples visible in this chunk include identity/class fields, control/status pairs, MSI data variants, DPA status/control, and ACS/PASID/ARI capability-control pairs.

No mutable software state is declared or modified.

## Dependencies and Integration

This header fragment depends on the generated naming and offset conventions used across AMDGPU ASIC register headers:

- Consumers must include this file or a wrapper that exposes these macros.
- Register access code must combine each `reg...` offset with its associated `reg..._BASE_IDX` where the local AMDGPU register accessor expects a base index.
- Bitfield masks and shifts are not defined in this offset header; consumers likely pair these offset macros with separate shift/mask headers for the same NBIO version.
- Correctness depends on the generated register database matching the NBIO 7.7.0 hardware block layout. The chunk itself provides no runtime validation.

## Risks

- Because this is generated hardware metadata, a wrong literal offset or `_BASE_IDX` silently directs MMIO/config-space access to the wrong register. That can cause device initialization, interrupt, power-management, PCIe capability, or error-reporting failures.
- Several logical names intentionally share offsets. Automated deduplication or refactoring must not collapse these names because each name documents a distinct field or capability view of the same dword.
- The line range starts and ends inside register blocks. Any per-file synthesis must merge this report with adjacent chunk reports before making whole-file statements about `DEV0_EPF2` or `DEV2_EPF0` completeness.
- The highly repetitive macro pattern makes hand edits risky. Changes should be regenerated from the authoritative register source rather than manually patched unless there is a tightly scoped hardware erratum.

## Unresolved Cross-Chunk References

- The `DEV0_EPF2` block begins before line 26656. Its address-block comment, base address, and earlier PCI/PCIe capability definitions must be taken from the previous chunk.
- The `DEV2_EPF0` block continues after line 29011. This chunk ends at `regBIF_CFG_DEV2_EPF0_1_PCIE_LANE_12_EQUALIZATION_CNTL_BASE_IDX`, so later lane-equalization entries and any trailing endpoint capabilities must be resolved from the next chunk.
- Whole-file include guards, license text, earlier NBIO/PCIe blocks, later endpoint-function blocks, and any final `#endif` are outside this chunk.
