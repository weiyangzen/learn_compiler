# Chunk Research: chunk_6caf0605ce00_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 14870-17307

## Scope

This chunk is a generated C preprocessor shift/mask segment for NBIO 7.7.0 PCIe configuration and root-port register fields. It contains only `#define` constants and register-name comments. There are no functions, structs, enums, executable statements, include directives, or include-guard boundaries in the requested range.

The range starts inside `BIF_CFG_DEV1_EPF0_PCIE_CAP_LIST`: its `CAP_ID` and `NEXT_PTR` shift macros and comment marker are on lines 14867-14869, before this chunk, while this chunk starts with the two masks on lines 14870-14871. The range ends inside `BIFPLR0_LANE_6_MARGINING_LANE_CNTL`: line 17308, just after the chunk, supplies the missing `LANE_6_MARGIN_PAYLOAD_MASK`.

Within the requested lines there are 2,157 `#define` lines: 1,078 `__SHIFT` constants and 1,079 `_MASK` constants. The count is uneven because the chunk begins with masks from a previous register group and ends before one mask in the final register group. There are 279 visible comment markers, including the `// addressBlock: nbio_pcie0_bifplr0_cfgdecp` transition at line 15386.

## APIs And Macro Surface

The public surface is the generated macro naming contract:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

Consumers normally pair these field constants with the matching register offset names from `nbio_7_7_0_offset.h`, then use AMDGPU field helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `REG_FIELD_SHIFT`, and `REG_FIELD_MASK`.

Major visible macro families are:

- `BIF_CFG_DEV1_EPF0_*` endpoint-function fields from the tail of `PCIE_CAP_LIST` through PCIe capability, device control/capability, link capability/status, MSI/MSI-X, vendor-specific enhanced capability, VC resources, AER correctable status and logs, BAR capability, power budgeting, DPA, secondary PCIe, ACS, PASID, LTR, ARI, 16GT PHY capability, and margining enhanced capability.
- `BIFPLR0_*` root-port/config decode fields starting at `// addressBlock: nbio_pcie0_bifplr0_cfgdecp`, including conventional PCI bridge fields such as vendor/device IDs, command/status, class/revision, base addresses, bus numbering, I/O and memory windows, capability pointer, interrupt fields, bridge control, subsystem ID, and power management.
- `BIFPLR0_PCIE_*` capability families for PCIe device/link/slot/root controls and status, MSI, MSI mapping, vendor-specific capability, virtual channels, device serial number, AER, secondary PCIe and per-lane equalization, ACS, multicast, LTR, ARI, DPC, Root Port PIO, ESM, Data Link Feature, 16GT PHY, and lane margining.
- Repeated per-lane definitions for `BIFPLR0_PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15, `BIFPLR0_LANE_0_EQUALIZATION_CNTL_16GT` through lane 15, and margining lane control/status pairs for lanes 0 through 5 plus the partial lane 6 control register at the end of the chunk.
- Large ESM capability bitmaps in `BIFPLR0_PCIE_ESM_CAP_1` through `BIFPLR0_PCIE_ESM_CAP_7`, with many one-bit capability fields for supported rates or ESM features.

## Control Flow

There is no runtime control flow in this header fragment. The implied driver and hardware flows are encoded by the field names:

1. PCI/PCIe enumeration uses identity, class, command/status, BAR, bus-number, I/O/memory-window, interrupt, capability-pointer, and capability-list fields.
2. Link setup and monitoring use PCIe capability, device/link/slot/root fields, link status, link bandwidth notification, equalization status, 16GT link fields, and per-lane equalization presets.
3. Interrupt setup uses MSI and MSI-X capability, address, data, table, PBA, pending, and mapping fields.
4. Power-management flows use PMI state/control fields, power-budgeting fields, DPA capability/status/control, DPA substate power allocation, and LTR capability fields.
5. Error-reporting flows use AER correctable and uncorrectable status/mask/severity fields, root error command/source fields, header and TLP prefix logs, DPC status/source fields, Root Port PIO status/mask/severity/system-error/exception fields, and ESM status/control/capability fields.
6. Capability-chain traversal is represented by repeated `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields in standard and enhanced capability list registers.
7. Lane diagnostics and tuning are represented by lane-indexed equalization and margining fields. Software must select the lane-specific register offset and the lane-specific field macros together.

Incorrect shift or mask values would affect control flow indirectly by causing callers to read, clear, set, or interpret the wrong hardware bits.

## State Represented

The chunk describes hardware-visible state but creates no mutable software state:

- Endpoint function state for `BIF_CFG_DEV1_EPF0`, including PCIe capabilities, link status, interrupt capabilities, VC resources, AER/status logs, BAR sizing metadata, DPA, ACS, PASID, LTR, ARI, 16GT PHY, and margining enhanced capabilities.
- Root-port bridge/configuration state for `BIFPLR0`, including identity, command/status, bridge decode windows, bus numbering, interrupt lines, bridge control, subsystem IDs, PM capability/control, PCIe device/link/slot/root registers, MSI metadata, and virtual-channel controls.
- Error and diagnostic state, including AER correctable/uncorrectable status classes, AER masks and severities, header-log and TLP-prefix-log dwords, DPC status, Root Port PIO status/masks/severities/exceptions/logs, ESM status/control/capabilities, parity mismatch status, lane error status, and margining status.
- Link and lane state, including link speed/width/status, device/link control 2 fields, equalization completion/status bits, 16GT local/RTM parity mismatch status, 16GT transmit presets, and lane margining receiver/type/usage/payload controls and status.
- Capability metadata state, including standard and enhanced capability list links, vendor-specific headers, serial-number dwords, multicast address/control fields, data-link feature capability/status, and large ESM capability bitmaps.

## Dependencies

- The direct C preprocessor dependency is the AMDGPU generated register-header include context. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes both `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h`.
- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`. It supplies matching register offsets such as `regBIF_CFG_DEV1_EPF0_0_PCIE_CAP_LIST`, `regBIF_CFG_DEV1_EPF0_0_PCIE_CAP`, `cfgBIFPLR0_VENDOR_ID`, and `cfgBIFPLR0_LANE_6_MARGINING_LANE_CNTL`.
- Field extraction and update depend on token-pasting helper macros in AMDGPU headers, including `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_GET_FIELD`, and `REG_SET_FIELD` from `amdgpu.h`.
- Register access depends on the appropriate AMDGPU MMIO, PCIe, PCIe-port, or SOC15 access helper chosen by the runtime caller, such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `RREG32_PCIE_EXT`, and `WREG32_PCIE_EXT`.
- The semantic contract depends on PCI/PCIe specification behavior for standard config fields, MSI/MSI-X, PM, VC, AER, ACS, PASID, LTR, ARI, DPC, Root Port PIO, lane equalization, lane margining, and Data Link Feature capabilities.
- Similar generated NBIO headers, including `nbio_7_2_0_sh_mask.h`, `nbio_7_9_0_sh_mask.h`, and `nbio_7_11_0_sh_mask.h`, provide comparison points but are separate ASIC-version contracts.

## Risks And Invariants

- Generated-map fidelity is the main invariant. Every `__SHIFT` macro must match its corresponding `_MASK` macro and the matching offset-header register name.
- The chunk boundaries split two register groups. A per-file or per-register summary must merge the preceding `BIF_CFG_DEV1_EPF0_PCIE_CAP_LIST` shift lines and the following `BIFPLR0_LANE_6_MARGIN_PAYLOAD_MASK`.
- Macro names are untyped. A wrong prefix, lane number, endpoint-function name, capability family, or ASIC-generation header can compile while targeting the wrong field contract.
- Status, mask, severity, command, control, log, and capability registers often have parallel-looking field names but different access semantics. The header exposes bit positions only; it does not encode read-only, write-one-to-clear, sticky, hardware-owned, or side-effect behavior.
- Repeated lane groups are high-risk for mechanical edits. `PCIE_LANE_*_EQUALIZATION_CNTL`, `LANE_*_EQUALIZATION_CNTL_16GT`, and `LANE_*_MARGINING_*` differ mainly by lane number and suffix.
- AER and Root Port PIO families repeat status, mask, severity, system-error, exception, and log layouts. Confusing those suffixes could change error reporting, severity classification, or diagnostics.
- ESM capability groups expose many one-bit rate/feature fields and some large reserved-looking ranges. Presence of a generated mask does not prove software should write or rely on that field without hardware documentation.
- Mask widths vary across byte, word, and dword shaped PCI config fields. Consumers must use the companion offset and access path rather than infer access size from a mask literal alone.

## Unresolved Cross-Chunk References

- Previous lines are needed to complete `BIF_CFG_DEV1_EPF0_PCIE_CAP_LIST` and to describe the earlier EPF0 conventional PCI and PM capability fields before line 14870.
- Next lines are needed to complete `BIFPLR0_LANE_6_MARGINING_LANE_CNTL`, continue `BIFPLR0_LANE_6_MARGINING_LANE_STATUS`, and cover the remaining margining lane registers after lane 6.
- The complete `BIFPLR0` address-block opening context and all numeric offsets live outside this chunk in the offset header and adjacent chunks.
- Runtime call sites that actively use these specific fields are outside this chunk. This report identifies the field contract but cannot determine which generated fields are actually programmed on supported hardware.
- Reset values, access permissions, reserved-bit requirements, write-one-to-clear behavior, and hardware side effects are not encoded in this shift/mask fragment and require default headers, offset headers, driver usage, or hardware documentation.
