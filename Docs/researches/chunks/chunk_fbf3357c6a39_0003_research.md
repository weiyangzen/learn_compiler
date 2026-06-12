# Chunk Research: chunk_fbf3357c6a39_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 4904-7365

## Scope

This chunk is a generated-style slice of the AMD NBIO 7.11.0 register shift/mask header. It is C preprocessor data only: no functions, structs, enums, globals, inline helpers, conditionals, or executable statements appear in the requested line range.

The range contains 2,131 `#define` lines: 1,065 field `__SHIFT` macros and 1,066 field `_MASK` macros. The one-extra mask count is explained by chunk boundaries: line 4904 starts inside `BIF_CFG_DEV2_RC_LANE_11_MARGINING_LANE_CNTL`, after two shifts for that register, and line 7365 ends one line before the final `BIF_CFG_DEV0_EPF1_LINK_STATUS2__DRS_MESSAGE_RECEIVED_MASK`.

The visible content covers:

- The tail of DEV2 root-complex PCIe lane margining and reset-time-reporting capability definitions.
- A complete `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` block for DEV0 EPF0 PCI/PCIe config-space field definitions.
- One standalone `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV` enhanced-capability list definition.
- The start of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, through most of `BIF_CFG_DEV0_EPF1_LINK_STATUS2`.

## APIs And Data Defined

The public API surface is the macro namespace consumed by AMDGPU/NBIO register helpers:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset of a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask of a field.
- Register names encode PCIe config hierarchy, function identity, and capability type, for example `BIF_CFG_DEV0_EPF0_DEVICE_CNTL2__LTR_EN_MASK` or `BIF_CFG_DEV0_EPF1_LINK_STATUS__CURRENT_LINK_SPEED_MASK`.

Visible DEV2 root-complex definitions:

- `BIF_CFG_DEV2_RC_LANE_11_MARGINING_LANE_CNTL` starts mid-register; visible fields include `LANE_11_USAGE_MODEL`, `LANE_11_MARGIN_PAYLOAD`, and all four masks for receiver number, margin type, usage model, and margin payload.
- `BIF_CFG_DEV2_RC_LANE_11_MARGINING_LANE_STATUS` through `BIF_CFG_DEV2_RC_LANE_15_MARGINING_LANE_STATUS` define per-lane receiver-number, margin-type, usage-model, and margin-payload status fields.
- `BIF_CFG_DEV2_RC_PCIE_RTR_ENH_CAP_LIST`, `BIF_CFG_DEV2_RC_RTR_DATA1`, and `BIF_CFG_DEV2_RC_RTR_DATA2` define Reset Time Reporting enhanced-capability metadata plus reset, data-link-up, FLR, D3hot-to-D0, and valid fields.

Visible DEV0 EPF0 definitions cover a full PCI/PCIe endpoint-function config-space map:

- Standard PCI header fields: vendor ID, device ID, command, status, revision/programming/class codes, cache line, latency, header type, BIST, BAR1-BAR6, adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor and power-management capabilities: vendor cap list, adapter ID write fields, PMI capability list, PMI capability fields, and PMI status/control fields.
- PCI Express base capability: PCIe cap list/capability fields, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI and MSI-X capabilities: cap-list pointers, MSI message control/address/data/mask/pending fields including 64-bit variants, and MSI-X table/PBA/message-control fields.
- PCIe vendor-specific and virtual-channel enhanced capabilities: enhanced-capability list/header fields, vendor-specific data words, port VC capability/control/status, and VC0/VC1 resource capability/control/status fields.
- Device serial number and Advanced Error Reporting: enhanced-capability metadata, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header log dwords, and TLP prefix logs.
- Resizable BAR and power-management extensions: BAR1-BAR6 capability/control fields, power-budgeting data select/data/capability, Dynamic Power Allocation capability/status/control, and DPA substate power-allocation registers 0-7.
- Secondary PCIe, lane equalization, and access-control/IOMMU-related capabilities: link control 3, lane error status, per-lane equalization control for lanes 0-15, ACS capability/control, ATS capability/control, Page Request Interface control/status/capacity/allocation, PASID capability/control, multicast capability/control/address/receive/block registers, LTR capability, and ARI capability/control.
- SR-IOV fields: SR-IOV enhanced-cap list, capability, control, status, initial/total/active VF counts, function dependency link, first VF offset, VF stride, VF device ID, supported/system page sizes, and VF BAR0-BAR5 fields.
- Data Link Feature and 16 GT/s PHY capabilities: DLF capability/status, 16GT enhanced-cap list, 16GT link cap/control/status, parity-mismatch status, and 16GT per-lane equalization control for lanes 0-15.
- Lane Margining: margining enhanced-cap list, port capability/status, and per-lane lane-margining control/status fields for lanes 0-15.
- VF resizable BAR and Reset Time Reporting: VF BAR1-BAR6 cap/control fields, RTR enhanced-cap list, and RTR data fields.

The standalone `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV` defines capability ID, version, and next-pointer fields for a GPU I/O virtualization vendor-specific enhanced capability.

Visible DEV0 EPF1 definitions start a second endpoint-function config-space map. They mirror the early EPF0 standard and PCIe capability shape through:

- Standard PCI header fields from vendor ID through max latency.
- Vendor cap, adapter ID write, and PMI capability/status-control fields.
- PCIe capability, device cap/control/status, link cap/control/status, device cap/control/status 2, link cap 2, link control 2, and most of link status 2.

## Control Flow

There is no runtime control flow in this chunk. The apparent order is generated register-map order:

1. Finish an already-open DEV2 root-complex lane-margining sequence for lanes 11-15.
2. Define DEV2 root-complex Reset Time Reporting enhanced-capability fields.
3. Enter the DEV0 EPF0 config-space address block.
4. Walk standard PCI header, legacy capability list, PCIe base capability, and many PCIe enhanced capabilities for EPF0.
5. Emit a GPU I/O virtualization vendor-specific enhanced-capability-list definition.
6. Enter the DEV0 EPF1 config-space address block and begin the same standard/PCIe capability progression.

Runtime sequencing lives in consumers that include this header with the matching offset header and then use register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, `WREG32_PCIE`, `REG_GET_FIELD`, `REG_SET_FIELD`, or direct mask/shift operations.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, take locks, or perform I/O.

The constants indirectly describe fields that consumers may use to program or inspect NBIO PCIe state. Misprogramming through these fields can affect PCI command/status behavior, BAR decode, MSI/MSI-X setup, PCIe link speed/width/power management, error reporting, LTR, ATS/PASID/PRI, SR-IOV VF exposure, virtual channels, resizable BARs, dynamic power allocation, lane equalization, lane margining, and reset-time-reporting behavior.

Several fields are status or capability descriptors rather than mutable controls. Examples include `*_STATUS`, `*_CAP`, `*_CAP_LIST`, `*_ENH_CAP_LIST`, lane equalization status, error status, link status, and margining status fields. Other fields are controls or enables, including PCI command bits, PMI status/control bits, device/link control bits, ACS/ATS/PASID/PRI control fields, SR-IOV control fields, MSI/MSI-X enable or mask bits, and lane margining control payloads. The header itself does not encode read-only, write-one-to-clear, sticky, or side-effect semantics.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` includes both `nbio/nbio_7_11_0_offset.h` and this `nbio/nbio_7_11_0_sh_mask.h`, making these macros part of the NBIO 7.11.0 AMDGPU register contract.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h` provides the matching register offsets and base-index macros. This chunk supplies field-level shifts and masks only.
- Common AMDGPU register helper macros combine offset names and field names through token pasting. For example, `REG_SET_FIELD(value, REGISTER, FIELD, new_value)` depends on `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` being spelled exactly as generated here.
- The ABI-like source for these numeric constants is generated ASIC register metadata outside this repository slice. This header alone cannot prove silicon-level correctness.
- Linux PCI/PCIe core concepts provide the semantic frame for many visible fields, but this file does not call PCI core APIs; it only names hardware-backed PCI configuration fields.

## Risks And Invariants

- The central invariant is exact field pairing: every complete field definition should have a matching `__SHIFT` and `_MASK` macro with the same register and field tokens. Token-pasted consumers can fail compilation on spelling drift and can silently corrupt register values on numeric drift.
- Boundary risk: the chunk starts inside `BIF_CFG_DEV2_RC_LANE_11_MARGINING_LANE_CNTL`. `LANE_11_RECEIVER_NUMBER__SHIFT` and `LANE_11_MARGIN_TYPE__SHIFT` are immediately before the range, while their masks are inside the range.
- Boundary risk: the chunk ends inside `BIF_CFG_DEV0_EPF1_LINK_STATUS2`. The `DRS_MESSAGE_RECEIVED__SHIFT` is visible, but its mask is one line after the requested range.
- EPF0 and EPF1 names are highly repetitive. Copy or generator errors that swap `EPF0` and `EPF1`, omit the function qualifier, or misalign a repeated field can compile but target the wrong PCI function's configuration layout.
- Lane-based definitions for equalization and margining are also highly repetitive. Lane-number mismatches are especially easy to miss because most masks and shifts are identical across lanes.
- Many visible fields are PCIe link-training, equalization, lane-margining, error-reporting, reset-time, and virtualization controls/status bits. Incorrect constants here could cause link retraining failures, bad diagnostics, incorrect VF exposure, broken MSI/MSI-X setup, malformed error handling, or power-management/link-state issues.
- BAR, VF BAR, MSI address/data, device serial number, and log registers span multiple dwords or low/high halves. Consumers must pair the correct registers and field widths; this shift/mask slice does not express cross-register assembly rules.
- Capability-list `NEXT_PTR` fields create linked PCI/PCIe capability chains. Bad values or wrong masks could make capability discovery skip, loop, or misidentify capabilities, but chain validity is outside this macro-only chunk.

## Unresolved Cross-Chunk References

- The earlier part of `BIF_CFG_DEV2_RC_LANE_11_MARGINING_LANE_CNTL` is before line 4904, including two missing shift macros required for a complete field pair.
- DEV2 root-complex margining definitions for lanes 0-10, plus the address-block comment that introduced the DEV2 RC group, are before this chunk.
- `BIF_CFG_DEV0_EPF1_LINK_STATUS2__DRS_MESSAGE_RECEIVED_MASK` is at line 7366, just after the requested range.
- The rest of the DEV0 EPF1 capability map, beginning with `BIF_CFG_DEV0_EPF1_MSI_CAP_LIST`, follows this chunk.
- Any later DEV0 EPF1 enhanced capabilities, later endpoint functions, final include guard closure, and file-level trailer are outside this range.
- Matching register offsets, SOC15 base-index definitions, and MMIO/PCI config access paths are in `nbio_7_11_0_offset.h` and AMDGPU runtime code, not in this chunk.
- Actual hardware sequencing for enabling MSI/MSI-X, changing PCIe link settings, programming SR-IOV, using ATS/PASID/PRI, resizing BARs, running lane equalization/margining, and clearing/logging AER state is implemented in consumer code and hardware documentation outside this header slice.
