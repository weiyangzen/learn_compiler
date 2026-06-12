# Chunk Research: chunk_9295b824f2eb_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 7421-9887

## Scope

This chunk is a generated AMD NBIO 7.0 shift/mask header slice. It contains preprocessor `#define` constants only: field shift macros named `REGISTER__FIELD__SHIFT` and field mask macros named `REGISTER__FIELD_MASK`, with `//REGISTER` and `// addressBlock` comments delimiting generated register groups. There are no functions, structs, enums, storage objects, include directives, preprocessor conditionals, or executable statements in this range.

The range defines 2,136 macros. It starts with the final two mask macros for `BIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL`, then covers the full `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp` address blocks, and then starts `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`. The EPF5 content stops inside `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_SEVERITY`, before the last two severity masks and before the EPF5 corrected-error status block.

Macro distribution in this chunk:

- `BIF_CFG_DEV0_EPF2_0_*`: 2 macros, both trailing `PCIE_ARI_CNTL` masks whose shift definitions are before the chunk.
- `BIF_CFG_DEV0_EPF3_0_*`: 790 macros across 123 register groups, a complete endpoint-function configuration block.
- `BIF_CFG_DEV0_EPF4_0_*`: 790 macros across 123 register groups, a complete endpoint-function configuration block.
- `BIF_CFG_DEV0_EPF5_0_*`: 554 macros across 76 visible register groups, an incomplete endpoint-function configuration block.

## APIs And Data Defined

The API surface is the generated macro namespace consumed by AMDGPU register helpers. Callers pass a register token and field token to macros such as `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`; those helpers token-paste names like `BIF_CFG_DEV0_EPF3_0_COMMAND__BUS_MASTER_EN__SHIFT` and `BIF_CFG_DEV0_EPF3_0_COMMAND__BUS_MASTER_EN_MASK`.

The two complete blocks, EPF3 and EPF4, expose the same register-field layout. Major groups include:

- Standard PCI configuration header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, BARs 1-6, `ADAPTER_ID`, `ROM_BASE_ADDR`, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor and power-management capabilities: `VENDOR_CAP_LIST`, writable adapter ID, `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, serial-bus revision `SBRN`, frame-length adjustment `FLADJ`, and `DBESL_DBESLD`.
- PCIe capability block: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus PCIe capability version 2 fields in `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2`.
- MSI and MSI-X capability fields: MSI capability pointer, message control, message address/data, mask and pending registers, 64-bit data/mask/pending variants, MSI-X message control, table BAR/offset, and PBA BAR/offset.
- SATA capability and indirect-port fields: `SATA_CAP_0`, `SATA_CAP_1`, `SATA_IDP_INDEX`, and `SATA_IDP_DATA`.
- PCIe extended capabilities: vendor-specific extended capability list/header/scratch registers; advanced error reporting list, uncorrectable error status/mask/severity, corrected error status/mask, AER capability/control, header logs, and TLP prefix logs.
- BAR enhanced capability and per-BAR controls: `PCIE_BAR_ENH_CAP_LIST`, `PCIE_BAR1_CAP` through `PCIE_BAR6_CAP`, and `PCIE_BAR1_CNTL` through `PCIE_BAR6_CNTL`.
- Power budget and DPA capabilities: power-budget extended capability list, data select, data, capability, DPA extended capability list, DPA capability, latency indicator, status, control, and substate power allocation 0-7.
- ACS and ARI capabilities: ACS extended capability list, ACS capability/control, ARI extended capability list, ARI capability, and ARI control.

The partial EPF5 block repeats the same layout through AER uncorrectable error severity. It includes the standard PCI header, PM capability, PCIe base capability, MSI/MSI-X, SATA, vendor-specific extended capability, and AER uncorrectable status/mask/severity groups visible up to line 9887. Its ACS, ARI, BAR enhanced, power-budget, DPA, corrected-error status/mask, AER capability/control, and log groups continue after the chunk.

## Control Flow

There is no local runtime control flow. The only ordering is generated declaration order:

1. Finish the already-open EPF2 ARI control register masks.
2. Emit a complete EPF3 endpoint-function config-space field map.
3. Emit a complete EPF4 endpoint-function config-space field map.
4. Start EPF5 and emit its field map through most of `PCIE_UNCORR_ERR_SEVERITY`.

Runtime control flow is in consumers that include the NBIO 7.0 offset and shift/mask headers, choose a register instance, and perform register reads, writes, or read-modify-writes. This chunk only supplies compile-time constants used by those paths.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read or write MMIO, update PCI config space, acquire locks, or mutate driver data structures.

The constants indirectly affect hardware state when used by consumer code to pack values into NBIO/PCIe registers or decode status bits. Fields in this range can influence or report:

- PCI command/status behavior such as I/O enable, memory enable, bus mastering, SERR, interrupt disable, parity and abort status, and capability-list presence.
- PCIe device/link capabilities and controls, including payload size, read-request size, relaxed ordering, no-snoop, correctable/nonfatal/fatal error reporting, link speed/width, ASPM, common clock, extended sync, retrain, hardware autonomous width/speed disable, and de-emphasis.
- MSI/MSI-X enablement, vector count, maskability, table/PBA BAR selection, and pending bits.
- SATA capability metadata and indirect data-port addressing.
- AER status, masks, severity policy, ECRC controls, multiple-header recording, and TLP/header logs.
- ACS/ARI routing and function grouping, plus DPA and power-budget reporting.

Because the macros are field masks and shifts only, they are meaningful only when paired with the matching register address definitions and correct access path for the NBIO 7.0 hardware block.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` supplies matching register offset macros. This chunk does not define any `mm*` or base-index address constants.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h` and `nbio_7_0_smn.h` are sibling generated NBIO 7.0 headers in the same directory and may supply reset/default or SMN-level metadata for adjacent NBIO code.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c` includes both `nbio_7_0_offset.h` and `nbio_7_0_sh_mask.h`, making it the direct NBIO 7.0 runtime consumer for many generated field names.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c` also includes both NBIO 7.0 offset and shift/mask headers.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h` includes the NBIO 7.0 offset and shift/mask headers for older power-management code paths.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.c` and `dcn21_resource.c` include the matching offset header; those paths depend on NBIO address constants even if they do not include this specific shift/mask header directly.
- The generic helper macros in `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` define `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`, which are the token-paste API these generated names are designed for.
- The generated hardware register database is an external source of truth. The local file shows field names, bit positions, and masks, but not reset behavior, access permissions, side-effect rules, or legal values.

## Risks And Invariants

- Boundary risk: lines 7421-7422 are only two trailing masks for `BIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL`; the corresponding register comment and shift macros are before this chunk.
- Boundary risk: EPF5 is incomplete. Line 9887 ends at `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_SEVERITY__MC_BLOCKED_TLP_SEVERITY_MASK`; the `ATOMICOP_EGRESS_BLOCKED` and `TLP_PREFIX_BLOCKED_ERR` severity masks are immediately after the chunk, followed by corrected-error status fields.
- EPF3 and EPF4 are highly repetitive generated blocks. The core invariant is that each endpoint-function prefix must use its own `EPF3`, `EPF4`, or `EPF5` token consistently; a wrong instance token can compile while targeting the wrong generated symbol or register address pairing.
- Field shift and mask pairs must stay synchronized. A one-bit error can corrupt adjacent PCIe control bits, misreport capability/status fields, mask the wrong AER condition, or change error severity policy.
- Some hardware field names themselves contain `MASK`, producing generated names like `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. String tooling must distinguish the semantic field name from the generated `_MASK` suffix.
- Several masks cover high bits or full 32-bit registers and use the `L` suffix, such as `0xFFFFFFFFL`, `0xFFFF0000L`, and `0xFFF00000L`. Kernel code normally treats register values as 32-bit unsigned data, but ad hoc signed arithmetic around these constants would be brittle.
- PCIe configuration fields include write-one-to-clear status bits, read-only capability bits, writable control bits, masks, severities, and BAR fields. This generated header does not encode access type, so consumers must know whether a field is safe to write, preserve, clear, or only read.
- Extended capability list `NEXT_PTR` and `CAP_VER` fields must match the actual config-space layout. Incorrect masks can break capability walking or make downstream PCIe logic see malformed capabilities.
- AER uncorrectable error, mask, and severity fields are security and reliability sensitive. Misinterpreting these bits can hide data-link/protocol/completion errors, classify fatal errors as nonfatal, or overreport benign conditions.
- Manual edits are high risk because this file is generated-style hardware metadata and must remain synchronized with offset/default headers, hardware documentation, and cross-generation NBIO variants such as `nbio_7_7_0_sh_mask.h`.

## Unresolved Cross-Chunk References

- The EPF2 `PCIE_ARI_CNTL` register group begins before line 7421; this chunk only sees the final two mask definitions.
- Earlier NBIO 7.0 chunks define EPF0, EPF1, EPF2, and other preceding register blocks. Those are needed to compare the full endpoint-function repetition pattern and to understand why this chunk begins mid-register.
- The next chunk, beginning at line 9888, completes `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_SEVERITY`, adds EPF5 corrected-error/AER/log/BAR/power/DPA/ACS/ARI groups, and continues the generated file.
- File-level license text, include guard, earlier address blocks, later address blocks, and the final `#endif` are outside this range.
- Register offsets and base indices are unresolved here and must be taken from `nbio_7_0_offset.h`.
- Reset values, access permissions, side effects, legal enum values, and required PCIe/NBIO sequencing are not encoded in this chunk. They must be resolved from the hardware register database, PCIe specification semantics, or consumer driver code.
