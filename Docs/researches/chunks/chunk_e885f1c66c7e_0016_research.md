# Chunk Research: chunk_e885f1c66c7e_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 36957-39403

## Scope

This chunk is a generated AMD NBIO 7.11.0 register bitfield header slice. It contains C preprocessor constants only: no functions, structs, enums, runtime branches, include directives, or include guard transitions are visible in this range.

The visible API consists of `#define` field metadata for PCIe/NBIO configuration registers. The naming convention is the standard AMD register-header form: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the already-positioned bit mask. Consumers are expected to combine these constants with matching register-address definitions from the corresponding `nbio_7_11_0_offset.h` header and common AMDGPU register helper macros.

The chunk begins in the middle of `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY` and ends in the middle of `BIF_CFG_DEV1_EPF0_0_LANE_15_MARGINING_LANE_CNTL`.

## APIs And Data Defined

The first section continues Root Complex 0 (`BIF_CFG_DEV1_RC0_*`) PCIe Advanced Error Reporting and extended capability field maps:

- Tail of `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY`, defining severity bits for unsupported request, ACS violation, internal uncorrectable, MC-blocked TLP, atomic-op egress-blocked, TLP-prefix-blocked, poisoned-TLP egress-blocked, and masks for the full visible AER uncorrectable-severity set.
- Correctable-error status and mask registers: receive error, bad TLP/DLLP, replay rollover, replay timeout, advisory nonfatal, and correctable internal error.
- AER capability/control and log registers: first-error pointer, ECRC generation/check controls, multi-header received controls, four TLP header-log dwords, root error command/status/source ID, and four TLP prefix-log dwords.
- Secondary PCIe extended capability metadata, link control 3, lane error status, and per-lane 8.0 GT/s equalization controls for lanes 0-15. Each equalization control register exposes downstream TX preset, downstream RX preset hint, upstream TX preset, and upstream RX preset hint fields.
- ACS extended capability, ACS capability, and ACS control fields for source validation, translation blocking, P2P request/completion redirect, upstream forwarding, P2P egress control, direct-translated P2P, and egress-control vectors.
- Data Link Feature (`DLF`) extended capability, local/remote DLF support bitmaps, and DLF exchange/valid bits.
- 16.0 GT/s PHY capability and status fields: link status, local/RTM parity mismatch bitmaps, and per-lane 16 GT/s DSP/USP TX preset fields for lanes 0-15.
- Margining extended capability, margining port capability/status, and per-lane margining control/status fields for lanes 0-15.
- Retimer (`RTR`) extended capability and visible `RTR_DATA1`/`RTR_DATA2` fields, including port number, retimer count, status/control bits, and message code.

The middle of the chunk starts a new address block marker, `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, and defines Endpoint Function 0 instance 0 (`BIF_CFG_DEV1_EPF0_0_*`) PCI/PCIe configuration-space field maps:

- Baseline PCI configuration header fields: vendor ID, device ID, command/status bits, revision/class codes, cache line, latency, header type, BIST, BAR 1-6 base-address fields, subsystem/adapter IDs, ROM base, capability pointer, interrupt line/pin, min grant, max latency, and vendor capability list.
- Power management capability and status/control fields: PM capability list, version, PME clock, immediate-readiness, device-specific init, auxiliary current, D1/D2 support, PME support, power state, no-soft-reset, PME enable/status, data select/scale, B2/B3 support, bus power enable, and PMI data.
- PCIe capability, device capability/control/status, and link capability/control/status fields. These cover max payload/read-request sizes, phantom/extended tags, error-reporting enables, relaxed ordering/no-snoop, FLR, link speed/width, ASPM/PM support, link training/retrain/disable, common clock, extended sync, link bandwidth notifications, DRS signaling, and data-link active state.
- PCIe Capability 2 registers: completion timeout, ARI, atomic operations, IDO, LTR, TPH, ten-bit tags, OBFF, TLP prefix support/blocking, emergency power reduction, FRS, supported speeds, crosslink, lower SKP OS support, RTM presence detect, DRS, and 8 GT/s equalization status.
- MSI and MSI-X capability fields: MSI enable/multi-message controls, 64-bit and per-vector masking capabilities, extended message data, message address/data, masks, pending bits, MSI-X table/PBA BIR and offset fields, and MSI-X table size/function mask/enable.
- SATA capability/index/data fields and vendor-specific PCIe extended capability fields.
- Virtual Channel extended capability and VC0/VC1 resource fields: port VC capability/control/status, TC/VC maps, arbitration capability/table offsets, rejection bits, and enable/load/status bits.
- Endpoint AER fields mirroring the RC0 error model: AER capability list, uncorrectable status/mask/severity, correctable status/mask, AER capability/control, TLP header logs, and TLP prefix logs.
- Resizable BAR extended capability and per-BAR 1-6 capability/control fields: supported size bitmaps, BAR index, total count, selected BAR size, and upper supported-size bits.
- Power Budgeting and Dynamic Power Allocation extended capability fields: data select, base power, data scale, PM state/substate, type, rail, system allocated bit, DPA substate maximum, transition latency unit/value, power allocation scale, latency indicator, DPA status/control, and substate power allocations 0-7.
- Secondary PCIe extended capability, link control 3, lane error status, 8 GT/s lane equalization controls for lanes 0-15, ACS, PASID, LTR, ARI, DLF, 16 GT/s PHY/link/parity/equalization, and PCIe margining fields.

The final visible section is the EPF0_0 margining lane register family. It fully defines margining control/status fields for lanes 0-14 and defines all but the final payload mask for lane 15 control inside this chunk.

## Control Flow

There is no executable control flow in this chunk. It is declarative compile-time metadata for decoding and constructing 32-bit PCIe/NBIO configuration register values.

The typical consuming flow is:

1. An AMDGPU NBIO or PCIe implementation file includes the matching NBIO offset header for register addresses and this `*_sh_mask.h` header for field positions.
2. Driver code uses helper macros such as `REG_GET_FIELD`, `REG_SET_FIELD`, or direct mask/shift operations to build or decode register values.
3. The resulting values are read from or written to PCIe/NBIO configuration space through AMDGPU MMIO/config-space access paths.

Within this range, the visible constants describe error reporting, PCI/PCIe capability advertisement and control, interrupt capability tables, virtual channels, resizable BARs, power budgeting/DPA, retimers, equalization, ACS/PASID/LTR/ARI, data-link features, 16 GT/s PHY status, and lane margining. The ordering and sequencing policy for programming those registers is outside this chunk.

## State And Data Effects

The header has no mutable software state and performs no reads or writes. Its constants describe hardware state fields that other code may read or program:

- AER fields report, mask, and classify correctable and uncorrectable PCIe errors; root error fields identify received error messages and source IDs.
- Link capability/control/status fields advertise and control link speed, width, power management, retraining, equalization, DRS, data-link active state, and bandwidth notifications.
- MSI/MSI-X fields describe interrupt delivery capability, message data/address locations, per-vector masking, pending bits, table location, and PBA location.
- ACS, PASID, ARI, LTR, DLF, VC, and vendor-specific capability fields expose protocol capabilities and routing/control state used by PCIe enumeration and driver policy.
- Resizable BAR, Power Budgeting, and DPA fields describe resource sizing and power/substate accounting controls for the endpoint.
- Lane equalization, 16 GT/s parity/status, retimer, and margining fields describe physical-link tuning and diagnostics on a per-lane basis.

The key invariant is bit-exactness. A wrong shift or mask still compiles but causes consumers to set or decode the wrong hardware bit, which can misreport PCIe capability state, corrupt configuration writes, or interfere with link training, error handling, interrupt setup, or power management.

## Dependencies

- The matching register-address definitions are outside this file, normally in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`. This chunk defines field positions only and cannot identify MMIO/config-space addresses by itself.
- Consumers depend on the AMD register macro naming convention. The token spelling is part of the source-level API because helper macros and call sites refer to names like `BIF_CFG_DEV1_EPF0_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
- The values are ASIC-specific to NBIO 7.11.0. Nearby NBIO generations may contain similar register names with different fields or masks.
- PCIe semantic dependencies are implicit: many fields mirror PCI Express Base Specification concepts such as AER, MSI/MSI-X, ACS, PASID, LTR, ARI, DLF, DPA, Resizable BAR, link equalization, and margining.
- The repeated lane and BAR families depend on consistent instance numbering. For example, `PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15 share the same bit layout, as do `LANE_0_MARGINING_LANE_*` through lane 15 and `PCIE_BAR1_*` through BAR6.

## Risks And Invariants

- This is generated hardware-contract data. Manual edits risk diverging from the authoritative register database and from the offset header generated for the same ASIC.
- The chunk boundaries split register definitions. A per-file merged report must join the earlier `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY` fields and the later `BIF_CFG_DEV1_EPF0_0_LANE_15_MARGINING_LANE_CNTL/STATUS` fields before treating either as complete.
- Some macro names intentionally contain repeated suffixes such as `*_MASK__SHIFT` and `*_MASK_MASK` for mask registers. These are not typographical errors; they distinguish a field named `..._MASK` from the generated field mask macro.
- Repeated lane families are high-risk for off-by-one or copy/paste errors. Lane index in the register name and field name must stay aligned across equalization, 16 GT/s preset, and margining control/status definitions.
- PCIe AER masks and severities are high-risk because incorrect bit definitions can hide fatal/nonfatal errors, report false source IDs, or classify uncorrectable errors with the wrong severity.
- Link control and equalization bits are high-risk because incorrect programming can retrain, disable, or mis-tune the link.
- BAR, MSI/MSI-X, and VC fields are high-risk because they affect resource sizing, interrupt routing, and traffic class/resource mapping.
- Fields with full-width masks such as TLP header logs, TLP prefix logs, BAR base addresses, MSI masks/pending bits, SATA IDP data, and vendor-specific dwords should not be treated as narrow fields.
- Reserved-looking all-ones fields such as `LINK_CAP_16GT__RESERVED_MASK` and `LINK_CNTL_16GT__RESERVED_MASK` need cautious read/modify/write handling by consumers even though this header only exposes masks.

## Unresolved Cross-Chunk References

- Lines before 36957 contain the comment heading and earlier shift definitions for `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY`; this chunk starts at `UNSUPP_REQ_ERR_SEVERITY__SHIFT` and therefore only partially covers that register.
- The RC0 PCIe configuration block began before this range. This chunk continues AER and extended capability definitions but does not include the full RC0 PCI/PCIe base capability context.
- The `addressBlock: nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` marker appears at line 37733, so the EPF0_0 endpoint function block starts within this chunk and continues past it.
- Lines after 39403 complete `BIF_CFG_DEV1_EPF0_0_LANE_15_MARGINING_LANE_CNTL` with `LANE_15_MARGIN_PAYLOAD_MASK`, then define `BIF_CFG_DEV1_EPF0_0_LANE_15_MARGINING_LANE_STATUS` and the EPF0_0 retimer capability/data fields.
- The matching offset/base-index data and all runtime users are outside this chunk. This report cannot determine absolute register addresses, access methods, reset values, or policy decisions from the visible lines alone.
