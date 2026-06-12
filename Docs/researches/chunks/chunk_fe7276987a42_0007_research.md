# Chunk Research: chunk_fe7276987a42_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 14806-17224

## Scope

This chunk is a generated C preprocessor register-field definition segment for the NBIO 7.2.0 `nbio_pcie0_bifplr0_cfgdecp` address block. It contains only `#define` macros for `BIFPLR0_*` field shifts and masks, with comment markers naming most registers. There are no functions, structs, enums, runtime branches, or data objects in this range.

The visible range starts at the first `BIFPLR0_STATUS` shift macro. The preceding `BIFPLR0_VENDOR_ID`, `BIFPLR0_DEVICE_ID`, `BIFPLR0_COMMAND`, and the `//BIFPLR0_STATUS` comment are outside this chunk. The range ends after only the first shift for `BIFPLR0_ESM_LANE_13_EQUALIZATION_CNTL_20GT`, so that register's remaining shift and mask macros are outside this chunk.

## APIs And Macro Surface

The exposed API is the generated preprocessor naming contract:

`BIFPLR0_<REGISTER>__<FIELD>__SHIFT`

`BIFPLR0_<REGISTER>__<FIELD>_MASK`

These constants describe bit positions and masks for PCI/PCIe configuration-space fields of the BIFPLR0 root-port-like block. Consumers combine them with matching `cfgBIFPLR0_*` register offsets, usually from `nbio_7_2_0_offset.h`, and AMDGPU register access helpers.

The chunk contains 2,171 `#define` lines across roughly 249 visible register groups. Important visible families are:

- Conventional PCI bridge/config fields from `BIFPLR0_STATUS` through class, header, BIST, bus numbering, I/O and memory windows, prefetchable windows, capability pointer, ROM base, interrupt line/pin, bridge control, and extended bridge control.
- Power management fields in `BIFPLR0_PMI_CAP_LIST`, `BIFPLR0_PMI_CAP`, and `BIFPLR0_PMI_STATUS_CNTL`, including PME support, power state, data select/scale, and PME status/enable.
- Core PCIe capability fields in `BIFPLR0_PCIE_CAP_LIST`, `BIFPLR0_PCIE_CAP`, `BIFPLR0_DEVICE_CAP`, `BIFPLR0_DEVICE_CNTL`, `BIFPLR0_DEVICE_STATUS`, `BIFPLR0_LINK_CAP`, `BIFPLR0_LINK_CNTL`, `BIFPLR0_LINK_STATUS`, `BIFPLR0_SLOT_*`, `BIFPLR0_ROOT_*`, and version-2 device/link/slot capability registers.
- MSI, subsystem ID, and MSI mapping fields in `BIFPLR0_MSI_*`, `BIFPLR0_SSID_*`, and `BIFPLR0_MSI_MAP_*`.
- PCIe enhanced capability families for vendor-specific data, virtual channels, device serial number, Advanced Error Reporting, secondary PCIe/link equalization, Access Control Services, multicast, L1 PM substates, Downstream Port Containment, Root Port PIO, ESM, Data Link Feature, 16GT PHY, lane margining, CCIX, and CCIX ESM control.
- Repeated per-lane groups for PCIe equalization lanes 0-15, 16GT lane equalization lanes 0-15, lane margining control/status lanes 0-15, and 20GT ESM equalization lanes 0-12 plus the partial lane 13 opening at the chunk boundary.

## Control Flow Encoded By Fields

There is no software control flow in the chunk. Hardware and driver sequencing is implied by the field names:

1. PCI/PCIe enumeration and configuration flows use status, command, class/header, bridge window, bus-number, capability pointer, interrupt, and root/slot/device/link control/status fields. This chunk starts after the command register, but status and downstream bridge state are visible.
2. Power-management flow is represented by PM capability and control bits such as PME support, PME enable/status, current power state, bridge support extensions, data select, data scale, and B2/B3 support.
3. Link training and link-management flow is represented by link capability/control/status fields, target link speed, retrain/link disable/common clock controls, ASPM, link bandwidth notification, equalization completion/status, de-emphasis level, and 16GT equalization controls.
4. Error-reporting flow is represented by AER uncorrectable/correctable status, mask, severity, root error command/status, error source ID, header logs, TLP prefix logs, DPC trigger/status fields, and Root Port PIO status/mask/severity/system-error/exception/log fields.
5. Capability-chain traversal is represented by repeated `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields in standard and enhanced capability list registers.
6. Per-lane equalization, margining, and ESM flow is encoded by repeated lane-indexed controls and status fields. Consumers must select the correct lane macro and pair it with the matching lane register offset.
7. CCIX ESM flow is represented by required/optional capability bits, current data rate, calibration complete, enable, calibration trigger, link reach target, retimer present, and equalization timeout fields.

## State Represented

The chunk models the BIFPLR0 PCIe configuration and extended-capability state:

- PCI bridge identity and decode state: revision/class, cache line/latency/header/BIST, primary/secondary/subordinate bus numbers, I/O and memory base/limit windows, prefetchable base/limit upper halves, ROM base, interrupt line/pin, and bridge-control bits.
- Status and error state: PCI status, secondary status, device status, link status, slot status, root status, AER status/masks/severity, DPC status, Root Port PIO status, parity mismatch status, lane error status, and margining status.
- Link and power state: PM capability/control, PCIe device/link/slot/root capability/control, ASPM and L1 PM substate capabilities/controls, data link feature capability/status, and 16GT/20GT/CCIX ESM link-related fields.
- MSI and subsystem metadata: MSI control/address/data fields, subsystem vendor/device identifiers, and MSI mapping support/address fields.
- Enhanced capability metadata: vendor-specific headers, VC resource capability/control/status, device serial number dwords, ACS capability/control, multicast controls and address windows, DLF, 16GT PHY capability, margining capability, and CCIX capability headers.
- Per-lane state: equalization controls for baseline PCIe lanes 0-15, 16GT equalization presets/status fields, lane margining control/status fields, and 20GT ESM DSP/USP transmit preset fields for lanes 0-12, with lane 13 incomplete.

## Dependencies

Visible direct dependencies are the C preprocessor and the inclusion context of the AMDGPU generated ASIC register headers. The macros are not useful by themselves; consumers need:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` for the matching `cfgBIFPLR0_*` register offsets. The offset header contains corresponding names such as `cfgBIFPLR0_STATUS`, `cfgBIFPLR0_LINK_CNTL`, `cfgBIFPLR0_PCIE_CCIX_ESM_CNTL`, and `cfgBIFPLR0_ESM_LANE_*_EQUALIZATION_CNTL_20GT`.
- AMDGPU register read/modify/write helpers and any generated accessor macros that combine offset, mask, and shift values.
- PCIe specification semantics for standard capability fields, AER, ACS, VC, L1 PM substates, DPC, Root Port PIO, lane margining, and link equalization.
- Hardware-generation context. Sibling NBIO headers such as `nbio_7_7_0_sh_mask.h` contain similar `BIFPLR0_*` definitions, but they are separate ASIC contracts and should not be assumed interchangeable.

## Risks And Sharp Edges

- The chunk boundaries are incomplete. `BIFPLR0_STATUS` is missing its local comment marker because the marker is on line 14805, and `BIFPLR0_ESM_LANE_13_EQUALIZATION_CNTL_20GT` is missing its second shift and both masks after line 17224.
- `BIFPLR0_VENDOR_ID`, `BIFPLR0_DEVICE_ID`, and `BIFPLR0_COMMAND` are immediately before this chunk. Any per-file summary of the BIFPLR0 block must include those earlier definitions.
- All symbols are untyped preprocessor macros. A wrong lane, capability, instance, or ASIC-version macro can compile while selecting the wrong hardware field.
- Many repeated fields differ only by lane number, capability family, or speed suffix, for example `PCIE_LANE_*_EQUALIZATION_CNTL`, `LANE_*_EQUALIZATION_CNTL_16GT`, `LANE_*_MARGINING_*`, and `ESM_LANE_*_EQUALIZATION_CNTL_20GT`. Mechanical edits or migrations have high copy/paste risk.
- Status, mask, severity, command, control, and clear-like fields have different hardware semantics even when their bit layouts look parallel. Generic code must not write status or one-shot control bits as if all registers were ordinary read/write storage.
- Reserved-looking full-width fields such as `BIFPLR0_PCIE_CCIX_ESM_OPTL_CAP__RESERVED_MASK` are exposed mechanically by the generator, but should not be treated as supported software controls.
- Mask widths vary between byte, word, and dword shaped registers. Consumers must use the matching register access width/address from the offset layer rather than inferring access size only from the mask literal.

## Unresolved Cross-Chunk References

- Previous lines are required for the full `nbio_pcie0_bifplr0_cfgdecp` opening and for complete `BIFPLR0_VENDOR_ID`, `BIFPLR0_DEVICE_ID`, `BIFPLR0_COMMAND`, and the `BIFPLR0_STATUS` comment marker.
- Next lines are required to complete `BIFPLR0_ESM_LANE_13_EQUALIZATION_CNTL_20GT`, then continue the remaining 20GT ESM lane equalization registers, the 25GT ESM lane equalization series, and later CCIX translation fields visible after this range.
- The offset/address definitions are outside this chunk. The companion offset header is needed to map every `BIFPLR0_*` field macro to a concrete config-space register address.
- Runtime users are outside this chunk. This report cannot determine which of these generated fields are actively programmed by AMDGPU versus included only as a complete hardware register contract.
