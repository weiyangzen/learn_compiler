# Chunk Research: chunk_51127ec836ca_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 24509-26933

## Scope

This chunk is a generated NBIO 7.2.0 register bitfield mask header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,170 `#define` entries across 2,425 source lines. The exported macro convention is the standard AMD register-header shape:

- `REGISTER__FIELD__SHIFT` gives the low bit position for a hardware register field.
- `REGISTER__FIELD_MASK` gives the packed mask for that field.

The chunk starts at the `BIFPLR3_LANE_3_MARGINING_LANE_CNTL` block and continues through the first two field macros of `BIFPLR4_LANE_4_EQUALIZATION_CNTL_16GT`. It also introduces a new visible address block comment, `addressBlock: nbio_pcie0_bifplr4_cfgdecp`, for the `BIFPLR4_*` PCIe bridge/root-port configuration register namespace.

## APIs And Data Defined

The visible API is a compile-time register-field metadata surface for NBIO PCIe configuration and extended capability blocks.

The first portion completes part of the `BIFPLR3` PCIe logical root block:

- `BIFPLR3_LANE_3_MARGINING_LANE_CNTL` through `BIFPLR3_LANE_15_MARGINING_LANE_STATUS` define per-lane margining command/status fields. Each lane uses the same shape: receiver number, margin type, usage model, and payload, with matching status variants.
- `BIFPLR3_PCIE_CCIX_CAP_LIST`, `BIFPLR3_PCIE_CCIX_HEADER_1`, `BIFPLR3_PCIE_CCIX_HEADER_2`, `BIFPLR3_PCIE_CCIX_CAP`, `BIFPLR3_PCIE_CCIX_ESM_REQD_CAP`, `BIFPLR3_PCIE_CCIX_ESM_OPTL_CAP`, `BIFPLR3_PCIE_CCIX_ESM_STATUS`, and `BIFPLR3_PCIE_CCIX_ESM_CNTL` expose CCIX/ESM capability, status, and control bit layouts.
- `BIFPLR3_ESM_LANE_0_EQUALIZATION_CNTL_20GT` through lane 15, and the parallel `25GT` lane family, expose DSP/USP TX preset fields for high-speed equalization.
- `BIFPLR3_PCIE_CCIX_TRANS_CAP` and `BIFPLR3_PCIE_CCIX_TRANS_CNTL` expose optimized TLP-format support and enable fields.

The majority of the chunk defines the start and most of the extended capability space for `BIFPLR4`:

- PCI-compatible header/configuration fields: vendor/device IDs, command/status, revision/class/prog-interface/cache/latency/header/BIST, bus numbering, IO/memory/prefetch windows, ROM base, interrupt line/pin, bridge control, external bridge control, vendor capability, and subsystem adapter ID.
- Power-management and base PCIe capability fields: `PMI_*`, `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, slot/root capability-control-status blocks, and PCIe capability version 2 blocks (`DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and empty slot v2 status/cap/control placeholders).
- MSI and vendor-specific capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data fields, `SSID_*`, `MSI_MAP_*`, and `PCIE_VENDOR_SPECIFIC_*`.
- Virtual channel fields: `PCIE_VC_ENH_CAP_LIST`, port VC capability/control/status, and VC0/VC1 resource capability/control/status blocks.
- Device serial number and Advanced Error Reporting fields: device serial enhanced capability, AER capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability-control, header logs, root error command/status, error source ID, and TLP prefix logs.
- PCIe secondary, lane equalization, ACS, multicast, L1 PM substate, and DPC/RP PIO fields: `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, `PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15, ACS capability/control, multicast address/block/overlay registers, L1 PM substate capability/control, DPC capability/control/status/source, RP PIO status/mask/severity/system-error/exception, and RP PIO header/prefix logs.
- ESM and data-link-feature fields: `PCIE_ESM_CAP_LIST`, ESM headers/status/control, `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7` bitmap fields covering advertised ESM rates from 8.0G through 28.0G, `PCIE_DLF_ENH_CAP_LIST`, `DATA_LINK_FEATURE_CAP`, and `DATA_LINK_FEATURE_STATUS`.
- 16 GT PHY fields: `PCIE_PHY_16GT_ENH_CAP_LIST`, reserved `LINK_CAP_16GT` and `LINK_CNTL_16GT`, `LINK_STATUS_16GT`, parity mismatch status registers, and the beginning of per-lane `LANE_n_EQUALIZATION_CNTL_16GT` definitions for lanes 0 through 4.

Several visible register families are intentionally repeated by lane, virtual channel, log index, or capability-number suffix. These repeated names are part of the macro API because generated driver code and token-pasting helpers often depend on exact suffix spelling.

## Control Flow

There is no runtime control flow in this chunk. The macros participate in driver control flow indirectly when AMDGPU/NBIO code assembles or decodes hardware register values.

Typical consuming flow:

1. A C file includes `nbio_7_2_0_offset.h` for register addresses and `nbio_7_2_0_sh_mask.h` for field positions/masks.
2. Driver code reads or writes the matching config-space/MMIO register address, often through AMDGPU register helpers.
3. Helper macros or direct mask/shift expressions use the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` definitions to preserve, set, clear, or decode individual fields.

The visible fields describe PCIe bridge/root-port behavior rather than a local software algorithm. They cover link training, bridge windows, MSI, power management, AER, virtual channels, ACS, multicast, L1 substates, DPC, CCIX/ESM, DLF, and per-lane equalization/margining state.

## State And Data Effects

The header chunk has no mutable C state and performs no reads or writes. Its constants describe mutable hardware state:

- `BIFPLR3_LANE_*_MARGINING_*` fields describe lane-margining command and status payloads.
- `BIFPLR3_PCIE_CCIX_*` and `BIFPLR4_PCIE_ESM_*` fields describe capability and control state for CCIX/extended speed-mode negotiation.
- `BIFPLR4_COMMAND`, `STATUS`, bridge-window, IRQ bridge-control, and root/slot/link/device fields describe standard PCI/PCIe configuration state that affects enumeration, memory/IO forwarding, bus-mastering, reset, link control, and error visibility.
- AER/DPC/RP PIO fields describe error status, masking, severity routing, source identification, and captured packet/header logs.
- VC, ACS, multicast, L1 PM substate, DLF, and lane-equalization fields describe negotiated features and lane/link behavior.

The failure mode of an incorrect macro is not local memory corruption in this file. It is silent hardware misprogramming or misdecoding in consumers: a wrong shift or mask may alter the wrong PCIe capability bit, hide an error, misread a status field, or program a different lane/preset than intended.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes both `nbio/nbio_7_2_0_offset.h` and `nbio/nbio_7_2_0_sh_mask.h`, making it the direct NBIO 7.2 C consumer visible in this tree.
- Display resource files `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` include the matching offset header, but the focused search found no direct inclusion of this mask header from those files.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`, supplies `cfgBIFPLR3_*` and `cfgBIFPLR4_*` register-address constants. Examples visible in the matching offset header include `cfgBIFPLR3_PCIE_CCIX_CAP_LIST`, `cfgBIFPLR4_VENDOR_ID`, `cfgBIFPLR4_PCIE_ESM_CAP_LIST`, `cfgBIFPLR4_DATA_LINK_FEATURE_CAP`, and `cfgBIFPLR4_LINK_CNTL_16GT`.
- Register access depends on AMDGPU's common register-field helper conventions, which expect exact macro names and pair shift/mask definitions with register symbols.
- Similar generated NBIO headers exist for other ASIC versions, for example `nbio_7_0_*` and `nbio_7_7_0_*`. Their presence is useful for comparison, but this chunk's NBIO 7.2.0 values must be treated as hardware-specific contract data.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any changed hex mask or shift can compile cleanly while changing how the driver programs PCIe bridge, link, error, DPC, or lane-equalization state.
- Macro names are API. Renaming or changing suffixes such as lane numbers, VC indices, error-status names, or capability numbers can break token-pasting consumers or generated tables even if numeric values remain unchanged.
- Repeated lane families must stay aligned. `BIFPLR3_LANE_3` through `15`, `BIFPLR4_PCIE_LANE_0` through `15`, and `BIFPLR4_LANE_0_EQUALIZATION_CNTL_16GT` onward use regular layouts; a copy/paste mismatch could affect only one lane and be difficult to detect.
- Status/mask/severity register families share similar field names with different semantic roles. For example, uncorrectable error status, mask, and severity use parallel fields; confusing them would alter reporting policy rather than observed status.
- Several fields are full-register masks such as header logs, prefix logs, serial-number words, and reserved 16 GT link-cap/control registers. Consumers must not assume all fields are narrow subfields.
- Some names contain `MASK` both as part of the register or field name and as the generated suffix, for example AER mask registers. These produce macros ending in forms like `_MASK_MASK`; that is expected generated naming, not a duplicate typo.
- This is generated-style hardware data. Manual edits risk divergence from the authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines before this chunk contain `BIFPLR3_LANE_2_MARGINING_LANE_CNTL` and `BIFPLR3_LANE_2_MARGINING_LANE_STATUS`, ending at line 24508. This chunk starts with lane 3, so the full margining-lane family is split across chunks.
- The matching address definitions for the visible macros are outside this file in `nbio_7_2_0_offset.h`; absolute register offsets cannot be derived from this chunk alone.
- The chunk ends mid-register at `BIFPLR4_LANE_4_EQUALIZATION_CNTL_16GT`, with only `LANE_4_DSP_16GT_TX_PRESET` and `LANE_4_USP_16GT_TX_PRESET` shift definitions visible. The masks for lane 4 and the subsequent 16 GT lane-equalization registers continue after line 26933.
- Later chunks likely continue the `BIFPLR4` 16 GT PHY/lane capability space and may add 32 GT or other higher-speed capability definitions visible in related NBIO generated headers.
- The actual runtime code paths that program or decode these PCIe fields are outside this header chunk. The direct include in `nbio_v7_2.c` establishes availability, but this chunk alone does not show which specific `BIFPLR3` or `BIFPLR4` fields are actively used by the driver.
