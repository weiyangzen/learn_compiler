# Chunk Research: chunk_1024d8b39bcb_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 10034-12482

## Scope

This chunk is a middle slice of the generated NBIO 4.3.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, include directives, or include-guard boundaries are visible in this range.

The range defines 2,124 `#define` entries for PCI/PCIe configuration-space bit positions and masks. The naming convention follows the rest of AMD's generated ASIC headers: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the field mask. Consumers combine these macros with matching register-address constants from `nbio_4_3_0_offset.h` and AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, and `WREG32_SOC15`.

## APIs And Data Defined

The chunk exports compile-time field metadata for two adjacent NBIO configuration address blocks:

- The first part continues the `BIF_CFG_DEV0_RC0` PCIe root-complex capability region. It starts inside the Device Serial Number enhanced capability list and covers serial-number data words, Advanced Error Reporting status/mask/severity/control/header-log/TLP-prefix-log fields, Secondary PCIe capability and lane equalization controls for lanes 0-15, ACS capability/control, Data Link Feature capability/status, 16 GT and 32 GT PHY/link/equalization fields, margining controls/status for lanes 0-15, alternate protocol fields, and RTR fields.
- Line 11082 marks a new address block, `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, after which the chunk defines `BIF_CFG_DEV0_EPF0_0` endpoint/PF0-style PCI configuration and PCIe extended capability fields.
- The EPF0 section includes standard PCI configuration fields: vendor ID, device ID, command, status, revision, class code, cache line/latency/header/BIST, BARs, CardBus CIS pointer, adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency, and vendor/adapter capability metadata.
- It then defines power-management capability/status-control fields, PCIe capability/device/link fields, MSI and MSI-X capability/table/PBA fields, vendor-specific enhanced capability fields, virtual-channel resources, device serial number, Advanced Error Reporting, BAR capability controls, power budget capability/data, Dynamic Power Allocation, Secondary PCIe lane equalization, ACS, PASID, Multicast, LTR, ARI, SR-IOV, Data Link Feature, and the first line of the EPF0 16 GT PHY enhanced capability list.

The repeated families are part of the macro API. Examples include lane equalization blocks for lanes 0-15, margining control/status pairs for lanes 0-15, BAR capability/control pairs for BAR1-BAR6, DPA substate power allocation entries 0-7, SR-IOV VF BAR entries 0-5, and VC0/VC1 resource blocks.

## Control Flow

There is no runtime control flow in this chunk. The visible macros affect driver control flow indirectly by allowing consuming C code to compose, update, and decode register values.

Typical consuming flow is:

1. NBIO 4.3 C code includes `nbio/nbio_4_3_0_offset.h` for register addresses and `nbio/nbio_4_3_0_sh_mask.h` for field layouts.
2. The code reads an MMIO or PCI configuration register, uses generated masks/shifts through field helpers, and writes the result back if it is programming hardware state.
3. Error-handling or feature-discovery paths may decode status/capability fields such as AER status bits, PCIe link/equalization status, ACS/PASID/ARI/SR-IOV capabilities, MSI/MSI-X layout, or power-management capability state.

Within this range, the implied hardware flows are PCIe configuration and capability management rather than algorithmic software logic: capability-list traversal, PCI command/status programming, link training/equalization reporting, AER status/masking/severity handling, virtualization setup through SR-IOV fields, interrupt capability setup through MSI/MSI-X fields, and optional PCIe feature controls for ACS, PASID, LTR, ARI, DPA, DLF, BAR sizing, and multicast.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable NBIO/PCIe hardware state:

- PCI command/status fields control or report I/O space, memory space, bus mastering, special cycles, parity response, SERR, fast back-to-back behavior, interrupt disable, detected parity error, signaled target abort, received target/master abort, signaled system error, and parity error detection.
- PCIe device/link capability and control fields describe payload size, phantom functions, extended tags, L0s/L1 latency, ASPM, read request size, common clock, retraining, slot clock, link bandwidth management, equalization status, completion timeout behavior, atomic operation support, OBFF, LTR, TPH, emergency power reduction, 10-bit tags, and other feature bits.
- AER fields describe uncorrectable and correctable error status, masks, severity policy, ECRC controls, header logs, TLP prefix logs, and root/endpoint reporting metadata.
- MSI/MSI-X fields describe message-control capabilities, message address/data registers, mask/pending bits, table offsets/BIRs, and PBA offsets/BIRs.
- SR-IOV fields describe VF enable/migration/MSE/ARI/10-bit-tag controls, VF counts and strides, VF device IDs, page-size negotiation, VF BARs, and migration-state array location.
- ACS, PASID, ARI, multicast, LTR, DPA, DLF, power-budget, BAR-control, lane equalization, lane margining, 16 GT, and 32 GT fields represent optional PCIe feature state that can change link behavior, routing/isolation, latency tolerance, virtualization exposure, diagnostics, and power behavior.

The main practical effect of these definitions is correctness of bit packing. A wrong shift or mask would not corrupt memory in this header, but it could cause consumer code to set, clear, preserve, or test the wrong hardware bit.

## Dependencies

- Direct NBIO 4.3 consumers in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`; each includes both `nbio/nbio_4_3_0_offset.h` and `nbio/nbio_4_3_0_sh_mask.h`.
- Display resource files `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` include the matching offset header but not this shift/mask header in the checked include search.
- The matching offset header supplies `reg...`, `mm...`, or similar address constants for the same register names. This chunk alone cannot identify absolute offsets or base indices.
- Register field helpers depend on the exact macro spelling and token-pasting convention. A helper call naming `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL` and `MAX_PAYLOAD_SIZE` expects both `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
- Many values mirror standardized PCI/PCIe capability layouts, but the generated names and availability are ASIC-specific. Similar groups appear in other NBIO generation headers, yet NBIO 4.3.0 values should be treated as the authoritative map for this ASIC generation.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Any mask/shift mismatch can silently program or decode the wrong PCIe/NBIO field.
- Macro names are a stable API for generated and hand-written consumers. Renaming a field, even with the same numeric value, can break token-pasting helpers or direct macro references.
- Repeated lane, BAR, DPA, VC, and SR-IOV blocks must remain instance-aligned. Copy/paste drift across lane 0-15, BAR1-BAR6, DPA substate 0-7, or VF BAR 0-5 groups would compile but affect the wrong hardware instance.
- Field widths vary widely. Some masks are single bits, some are packed multi-bit fields, and many payload fields use full-width `0xFFFFFFFFL`; consumers must not assume all fields are narrow control bits.
- Several definitions describe status or write-one-to-clear style hardware registers by naming convention, especially AER status fields. Correct clear semantics are determined by hardware and consuming code, not by this mask header.
- The line range starts and ends mid-capability block. Chunk-local completeness checks must account for field groups split across neighboring chunks.
- This is generated-style hardware contract data. Manual edits risk divergence from the source register database, matching offset header, defaults, and other NBIO generation headers.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the start of `BIF_CFG_DEV0_RC0_PCIE_DEV_SERIAL_NUM_ENH_CAP_LIST`, including its `CAP_ID` shift at line 10033. This chunk starts with the remaining fields and masks for that same capability-list register.
- Earlier chunks contain the beginning of the `BIF_CFG_DEV0_RC0` configuration/capability space, including standard PCI fields and the VC1 resource-control fields immediately preceding this range.
- Line 11082 switches to the `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block. The relationship between this EPF0 block and preceding RC0 block is visible only as generated address-block comments; address offsets and base-index metadata are outside this chunk.
- Lines after this chunk complete `BIF_CFG_DEV0_EPF0_0_PCIE_PHY_16GT_ENH_CAP_LIST` by adding `CAP_VER`, `NEXT_PTR`, and masks, then continue into EPF0 16 GT link capability/control/status and lane equalization definitions.
- The full header's include guard, initial register groups, later register groups, and closing `#endif` are outside this chunk.
- Actual programming paths for PCIe capabilities, AER, SR-IOV, MSI/MSI-X, ACS, PASID, link equalization, margining, DLF, and DPA are outside this header. The chunk exposes the field API but does not show which features are enabled on a given board or ASIC instance.
