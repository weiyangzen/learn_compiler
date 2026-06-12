# Chunk Research: chunk_62041355e3f4_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 58655-61100

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.7.0 shift/mask header. It contains preprocessor constants only: register-field `__SHIFT` values and positioned `_MASK` values for PCI/PCIe configuration-space fields under the NBIO BIF config blocks. There are no C functions, structs, enums, inline helpers, storage definitions, includes, conditionals, or executable statements in this line range.

The requested range contains 2,132 `#define` entries: 1,066 shift constants and 1,066 mask constants. The chunk starts inside the `BIF_CFG_DEV1_EPF1_0_COMMAND` register definition and ends inside the `BIF_CFG_DEV2_EPF0_0_LANE_5_MARGINING_LANE_STATUS` register definition.

## APIs And Macro Surface

The exported API is the macro namespace itself. Driver code that includes this header can use each register-field pair to build or decode register values:

- `BIF_CFG_DEV1_EPF1_0_<REG>__<FIELD>__SHIFT` gives the low bit position for a field in DEV1 endpoint function 1 config space.
- `BIF_CFG_DEV1_EPF1_0_<REG>__<FIELD>_MASK` gives the already-positioned bit mask for that field.
- `BIF_CFG_DEV2_EPF0_0_<REG>__<FIELD>__SHIFT` and `_MASK` provide the same service for DEV2 endpoint function 0 config space.

Visible `DEV1_EPF1` register groups include:

- Standard PCI header fields from the tail of `COMMAND` through status, revision, class, cache line, latency, header, BIST, BAR1-BAR6, CIS pointer, subsystem IDs, ROM base, capability pointer, interrupt line/pin, min grant, max latency, vendor capability, and writeable adapter ID aliases.
- Power-management capability fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, plus USB-related `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- Core PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capabilities: MSI and MSI-X capability list, control, address/data, mask, pending, table, and PBA fields.
- PCIe enhanced capabilities: vendor-specific, Advanced Error Reporting, BAR enhanced capability, power budget, Dynamic Power Allocation, Access Control Services, PASID, and ARI fields.

Visible `DEV2_EPF0` register groups include:

- Standard PCI header and PCIe core capability fields similar to the DEV1_EPF1 block, beginning with `VENDOR_ID`, `DEVICE_ID`, and the complete `COMMAND` block.
- MSI/MSI-X, vendor-specific enhanced capability, Virtual Channel capability and resource registers, Advanced Error Reporting, BAR enhanced capability, power budget, and Dynamic Power Allocation fields.
- Secondary PCIe, link-control 3, lane error status, 8.0 GT/s per-lane equalization control for lanes 0-15, ACS, PASID, Latency Tolerance Reporting, ARI, Data Link Feature, and 16.0 GT/s PHY enhanced capability fields.
- 16.0 GT/s status and training fields: link status, parity mismatch status, and lane 0-15 downstream/upstream transmit preset controls.
- PCIe margining enhanced capability fields: port capability/status and lane margining control/status blocks for lanes 0-5, with the final lane 5 status mask set incomplete at the range boundary.

Representative field categories include PCI command enables, status/error bits, class/revision identifiers, BAR payloads, capability IDs and next pointers, power state and PME controls, PCIe device/link capability and control bits, MSI/MSI-X metadata, AER correctable/uncorrectable error bits, ACS/PASID/ARI enablement, VC resource configuration, DPA substate power allocation, lane equalization presets, 16 GT/s link equalization status, data-link feature support, and PCIe margining lane payload/status fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative file order:

1. Complete most of `BIF_CFG_DEV1_EPF1_0_COMMAND` after the first shift macro that appears in the previous chunk.
2. Enumerate the remainder of the DEV1_EPF1 PCI/PCIe configuration-space field masks and shifts through ARI control.
3. Enter the visible `addressBlock: nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp` marker.
4. Enumerate DEV2_EPF0 standard PCI, PCIe, MSI/MSI-X, VC, AER, BAR, power, DPA, secondary PCIe, lane equalization, ACS/PASID/LTR/ARI/DLF, 16 GT/s PHY, and margining fields.
5. Stop in the middle of the DEV2_EPF0 lane 5 margining status register.

Actual control flow lives in external AMDGPU code that includes this header, reads or writes the corresponding hardware registers, and applies these masks and shifts through register access helpers.

## State And Data Semantics

The chunk defines no software-owned mutable state. It describes hardware register layout: which bits in PCIe configuration-space registers represent particular control, capability, and status fields.

Important state represented by the macros:

- Device identity and enumeration state: vendor/device IDs, class/subclass/prog-if, revision IDs, header type, BARs, capability pointers, subsystem IDs, and interrupt routing fields.
- PCI command/status state: I/O and memory access enables, bus mastering, SERR/parity handling, interrupt disable, capability-list presence, abort/error status, and parity-error detection.
- Power-management state: D-state selection, PME enable/status, data select/scale, auxiliary current, D1/D2 support, bus power enable, and PM data.
- PCIe device/link state: max payload/read request size, relaxed ordering, no-snoop, error-reporting enables, phantom functions, extended tags, link speed/width, ASPM/L0s/L1 controls, common clock, retraining, bandwidth management, target link speed, equalization requests, and link status flags.
- Error-reporting state: AER uncorrectable/correctable status, masks, severity, ECRC controls, first-error pointer, header logs, and TLP prefix logs.
- Resource and isolation state: BAR enhanced controls, ACS capability/control, PASID capability/control, ARI capability/control, VC resource capability/control/status, and LTR latency values.
- Interrupt state: MSI/MSI-X enablement, multi-message capability/enable fields, 64-bit addressing, per-vector masking, MSI payloads, MSI-X table/PBA metadata, and pending/mask bits.
- Link training and signal-integrity state: 8 GT/s lane equalization presets, 16 GT/s equalization completion/phases/request bits, parity mismatch status, 16 GT/s lane transmit presets, and PCIe margining port/lane control and status payloads.

The macros use a mix of 8-bit, 16-bit, and 32-bit-looking masks, all expressed as C integer literals with an `L` suffix. Some masks cover full registers, for example BAR payloads and log words. Others cover single-bit flags or packed multi-bit numeric fields that callers must shift and mask correctly.

## Dependencies

Direct dependencies are limited to the C preprocessor and the generated AMD register naming convention. This file segment provides field positions only; it does not define register addresses or access methods.

Expected companion dependencies include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`, which provides matching `regBIF_CFG_*` address macros and base index constants.
- AMDGPU/NBIO/PCIe register access helpers that read, write, or read-modify-write MMIO or PCI configuration-space registers.
- Bitfield helper idioms used elsewhere in AMDGPU, where callers combine `_MASK` and `__SHIFT` constants to insert or extract field values.
- Hardware documentation or generated metadata outside this chunk for reset values, read/write permissions, write-one-to-clear behavior, side effects, legal enumerated values, and required sequencing.

No local include dependency, function dependency, or data dependency is introduced by the chunk itself.

## Risks And Edge Cases

- This is hardware ABI data. A wrong shift or mask can make external code program the wrong PCIe config bits, affecting enumeration, BAR decoding, bus mastering, interrupts, power management, AER, ACS/PASID/ARI isolation, lane equalization, or margining.
- The chunk begins and ends inside register definitions. Auditing only this range can miss fields required to treat `BIF_CFG_DEV1_EPF1_0_COMMAND` and `BIF_CFG_DEV2_EPF0_0_LANE_5_MARGINING_LANE_STATUS` as complete registers.
- Status fields and control fields are interleaved in the same header style. Callers must know from the hardware spec whether a field is read-only, writeable, write-one-to-clear, sticky, strap-derived, or side-effecting.
- Reserved-looking or full-register masks are not evidence that every bit is safe to write. Read-modify-write code should preserve unrelated and reserved bits unless the hardware programming guide says otherwise.
- PCIe capability lists contain `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields, but this chunk does not validate capability-chain topology. Incorrect offsets or stale companion address macros would break config-space traversal.
- Repeated per-lane blocks for lanes 0-15 and margining lanes are mechanically regular. Manual edits are easy to misapply to the wrong lane or to desynchronize shift/mask pairs.
- Multi-bit fields such as link width, target link speed, max payload size, VC arbitration tables, PASID width, LTR latency, equalization presets, and margining payloads require legal encoded values from outside this header.

## Unresolved Cross-Chunk References

- Line 58655 starts after `BIF_CFG_DEV1_EPF1_0_COMMAND__IO_ACCESS_EN__SHIFT` at line 58654. The register comment and that first shift macro are in the previous chunk, while this chunk contains the rest of the `COMMAND` shifts and all visible `COMMAND` masks.
- The preceding DEV1_EPF1 `VENDOR_ID` and `DEVICE_ID` blocks are outside this range, so this chunk does not contain the full DEV1_EPF1 config-space map from its beginning.
- The DEV2_EPF0 address block begins at line 59625, but this chunk does not include any higher-level description of why DEV2_EPF0 differs from DEV1_EPF1; that must come from adjacent generated address/header metadata or driver call sites.
- Line 61100 ends before `BIF_CFG_DEV2_EPF0_0_LANE_5_MARGINING_LANE_STATUS__LANE_5_MARGIN_PAYLOAD_STATUS_MASK` at line 61101. The next chunk completes lane 5 status and continues with lane 6 and later margining blocks.
- Register addresses, base indices, reset defaults, access widths, side-effect semantics, and the driver paths that consume these constants are outside this line range and must be resolved from companion offset headers, call sites, or hardware documentation.
