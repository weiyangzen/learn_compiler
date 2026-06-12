# Chunk Research: chunk_f90d3496b801_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 53745-56213

## Scope

This chunk is a generated NBIO 7.7.0 shift/mask header slice for PCI configuration-space register fields under `BIF_CFG_DEV0`. It contains only C preprocessor constants: `*_SHIFT` bit positions and `*_MASK` bit masks. There are no functions, types, enums, inline helpers, or executable statements.

The range starts in the middle of `BIF_CFG_DEV0_EPF4_0_PCIE_CORR_ERR_MASK`, after that register's shift definitions and at the mask definitions for correctable PCIe errors. It then covers the remainder of the EPF4 PCIe extended capability tail, complete EPF5 and EPF6 field definitions, and the beginning of EPF7. The range ends in the middle of `BIF_CFG_DEV0_EPF7_0_DEVICE_CAP`, after the first seven shift definitions and before the remaining shifts and all masks for that register.

The visible block contains 2,131 `#define` lines and 332 comment lines. The defines are almost exactly paired as shifts and masks: 1,065 visible `__SHIFT` constants and 1,066 visible `_MASK` constants. The one extra mask is caused by the chunk starting after the EPF4 correctable-error-mask shifts.

## APIs And Data Defined

- The public API is the macro namespace `BIF_CFG_DEV0_EPF{4,5,6,7}_0_*__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF{4,5,6,7}_0_*__<FIELD>_MASK`.
- These macros describe bitfield layout for NBIO PCI/PCIe endpoint-function configuration registers. Consumers combine them with matching offset macros from `nbio_7_7_0_offset.h` and register access helpers such as `REG_GET_FIELD` or `REG_SET_FIELD`.
- Numeric constants use hexadecimal bit positions such as `0x0`, `0x8`, `0x10`, and masks with an `L` suffix such as `0x00000001L`, `0xFFFF0000L`, and `0xFFFFFFFFL`.
- The EPF4 tail covers advanced PCIe capabilities after correctable error masking: advanced error capability/control, header logs, TLP prefix logs, BAR enhanced capability and BAR1-BAR6 controls, power budget capability, dynamic power allocation, ACS, PASID, and ARI.
- EPF5 and EPF6 are complete repeated endpoint-function blocks in this range. Each includes standard PCI config fields, PCI power management, PCIe capability, device/link capability and control, MSI/MSI-X, vendor-specific enhanced capability, PCIe advanced error reporting, BAR enhanced capability, power budget, DPA, ACS, PASID, and ARI.
- EPF7 begins with the standard PCI config and early PCIe capability fields: vendor/device ID, command/status, revision/class/header/BIST, BARs, subsystem IDs, ROM/capability pointers, interrupt/min/max fields, vendor capability, power management, SBRN/FLADJ/DBESL, PCIe capability list/capability, and the first part of device capability.

Notable repeated register-field patterns include:

- Standard PCI config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class fields, cache/latency/header/BIST, base-address registers, subsystem IDs, ROM base, interrupt line/pin, and grant/latency fields.
- PCI power management: `PMI_CAP_LIST`, `PMI_CAP`, and `PMI_STATUS_CNTL`, with fields for power state, PME enable/status, data select/scale, and PMI data.
- PCIe core capability: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and version-2 capability/control/status variants.
- Interrupt message capability: MSI list/control/address/data/mask/pending registers and MSI-X list/control/table/PBA registers.
- PCIe AER: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, header logs, and TLP prefix logs.
- PCIe extended capabilities: vendor-specific, BAR enhanced capability, power budget, DPA, ACS, PASID, and ARI.

## Control Flow

There is no local runtime control flow. The file is compile-time metadata for hardware register access.

The normal consuming flow is:

1. NBIO 7.7.0 code includes `nbio_7_7_0_offset.h` and this shift/mask header.
2. Code selects a register offset macro such as `regBIF_CFG_DEV0_EPF5_0_PCIE_CAP`.
3. Code uses a field macro pair such as `BIF_CFG_DEV0_EPF5_0_PCIE_CAP__DEVICE_TYPE__SHIFT` and `BIF_CFG_DEV0_EPF5_0_PCIE_CAP__DEVICE_TYPE_MASK` through AMD register helper macros.
4. The helper masks, shifts, reads, or updates the field in an MMIO or PCIe configuration-space register.

This chunk can therefore alter driver behavior only indirectly. If a shift or mask is wrong, later register reads may decode the wrong field and later writes may modify the wrong bits, affecting PCIe capability reporting, link control/status handling, interrupt setup, AER policy, BAR sizing/control, power-budget reporting, DPA state, ACS/PASID/ARI features, or endpoint-function configuration.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for NBIO endpoint functions EPF4 through EPF7.
- EPF5 and EPF6 use complete blocks of field constants in this chunk, so their visible state model includes standard PCI config state, PCIe link/device state, MSI/MSI-X state, AER state, BAR enhanced capability state, power and DPA state, ACS security/isolation state, PASID state, and ARI forwarding/state.
- EPF4 state is only partially visible: the chunk starts at the mask half of `PCIE_CORR_ERR_MASK`, then continues through later extended capability state.
- EPF7 state is only partially visible: the chunk includes early standard/PM/PCIe fields and starts `DEVICE_CAP`, but its remaining `DEVICE_CAP` fields and subsequent PCIe device/link/AER/extended capability blocks are outside the range.
- Repeated fields such as `CAP_ID`, `CAP_VER`, `NEXT_PTR`, `VERSION`, `POWER_STATE`, `PME_STATUS`, `MAX_PAYLOAD_SUPPORT`, and BAR size/index fields are part of PCI/PCIe config-space interpretation and should stay aligned with PCIe spec bit locations and the matching generated offset header.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes both `nbio/nbio_7_7_0_offset.h` and this header. In the visible local tree, direct C inclusion is centralized there.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` supplies the matching `regBIF_CFG_DEV0_EPF*_0_*` register offsets and `_BASE_IDX` constants. The offset header shows EPF5 at address block `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp` with base address `0x10145000`, EPF6 at `0x10146000`, and EPF7 at `0x10147000`.
- AMD register helpers/macros outside this chunk, including `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `SOC15_REG_OFFSET`, `REG_GET_FIELD`, and `REG_SET_FIELD`, are the expected consumers of these shifts and masks.
- The chunk depends on generated naming conventions: register comments name the register group, while each define encodes register name, field name, and whether it is a shift or mask.
- Related NBIO generated headers for other ASIC revisions, such as `nbio_7_2_0_sh_mask.h`, carry similar EPF field layouts and can be used as comparison material, but this file remains the NBIO 7.7.0 contract.

## Risks And Invariants

- Field-name and suffix spelling are API. Token-pasting helper macros and direct references require exact names such as `__SHIFT` for shifts and `_MASK` for masks.
- Shift/mask pairs must remain semantically aligned. A mask can compile with the wrong shift, but field extraction or update will silently become wrong.
- The range starts and ends inside register definitions. Chunk-local pair counting is misleading unless neighboring chunks are considered: EPF4 `PCIE_CORR_ERR_MASK` shifts are before line 53745, and EPF7 `DEVICE_CAP` remaining shifts/masks are after line 56213.
- EPF5 and EPF6 are highly repetitive and nearly isomorphic. Copy/paste or generator drift between endpoint functions could compile while targeting the wrong function's register field namespace.
- Shared offsets in the matching offset header are intentional for subfields of the same PCI config dword, for example vendor/device ID, command/status, class-code bytes, interrupt line/pin/min/max, and capability list/control pairs. Duplicate offsets should not be treated as errors without checking field masks.
- Full-width masks such as `0xFFFFFFFFL` for header/TLP log and BAR/base-address fields must remain unsigned-width compatible with their consuming register type.
- Security and virtualization-related fields, especially ACS, PASID, ARI, and AER masks/severity bits, are sensitive. Incorrect field definitions can misreport isolation capabilities or configure the wrong error-handling policy.
- Generated headers should generally be regenerated from the ASIC register database rather than manually edited, because field layout mistakes are hard to detect with ordinary build tests.

## Unresolved Cross-Chunk References

- Lines before 53745 contain the register comment and all `__SHIFT` definitions for `BIF_CFG_DEV0_EPF4_0_PCIE_CORR_ERR_MASK`; this chunk only sees the corresponding `_MASK` constants.
- Earlier EPF4 standard PCI, PCIe device/link, MSI/MSI-X, vendor-specific, AER status/severity, and the beginning of correctable-error definitions are outside this chunk.
- Lines after 56213 complete `BIF_CFG_DEV0_EPF7_0_DEVICE_CAP` with `CAPTURED_SLOT_POWER_SCALE`, `FLR_CAPABLE`, and all `DEVICE_CAP` masks, then continue the rest of EPF7's PCIe capability and extended capability blocks.
- Absolute register-address behavior cannot be validated from this shift/mask chunk alone; it requires the matching `nbio_7_7_0_offset.h` offsets/base indexes and the SOC15/NBIO base address machinery.
- Actual runtime use of these EPF4-EPF7 field macros is not visible in this chunk. The local tree directly includes the header from `amdgpu/nbio_v7_7.c`, but no direct C references to the EPF-specific names were found in the main AMD driver source directories searched.
- The generator or original ASIC register database is not present in the chunk, so the authoritative reason for EPF-specific repetition, reserved gaps, and capability-list ordering remains external.
