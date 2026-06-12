# Chunk Research: chunk_4086e9f2212c_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 44303-46752

## Scope

This chunk is a data-only slice of the generated AMD NBIO 7.11.0 shift/mask header. It contains C preprocessor constants for hardware register bitfields. There are no functions, structs, enums, inline helpers, include directives, runtime branches, or storage definitions in this range.

The range contains 2,134 visible `#define` lines across 2,450 source lines. The macro API follows the generated AMD register-header convention:

- `REGISTER__FIELD__SHIFT` gives the low bit position for a field.
- `REGISTER__FIELD_MASK` gives the field mask.

The visible register namespace is PCI/NBIF configuration space for device 2 endpoint functions:

- `BIF_CFG_DEV2_EPF1_0_*`: continuation from `DEVICE_CNTL2` masks, then the later PCIe capability, MSI/MSI-X, SATA, vendor-specific, AER, resizable BAR, power budget, DPA, ACS, PASID, ARI, and RTR definitions.
- `BIF_CFG_DEV2_EPF2_0_*`: a full visible endpoint-function block from standard PCI identity/header fields through RTR data.
- `BIF_CFG_DEV2_EPF3_0_*`: a partial endpoint-function block from standard PCI identity/header fields through the start of `PCIE_PWR_BUDGET_ENH_CAP_LIST`.

## APIs And Data Defined

The public API surface is the macro namespace itself. Consumer code includes this header with `nbio_7_11_0_offset.h` and uses exact register/field names with AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, direct mask/shift operations, and SOC15 register access paths.

The EPF1 portion starts inside `BIF_CFG_DEV2_EPF1_0_DEVICE_CNTL2`, with only the final masks visible for emergency power reduction request, ten-bit tag requester enable, OBFF enable, and end-end TLP prefix blocking. It then defines:

- PCIe Gen2 link capability/control/status fields: supported link speeds, crosslink, SKP OS support, RTM presence detection, DRS, target link speed, compliance controls, autonomous speed disable, deemphasis, transmit margin, equalization status, and downstream component presence.
- MSI and MSI-X fields: capability-list ID/next pointer, MSI enable/multiple-message/64-bit/per-vector/extended-data controls, MSI message addresses/data/masks/pending bits including 64-bit variants, MSI-X table size/function mask/enable, table BIR/offset, and PBA BIR/offset.
- SATA capability/IDP fields: capability revisions, BAR location/offset, IDP index/data, and reserved fields.
- Vendor-specific extended capability fields: enhanced capability header, VSEC header, and two full-width scratch registers.
- PCIe Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER control, TLP header logs, and TLP prefix logs.
- Resizable BAR fields for BAR1-BAR6: supported size, BAR index, total BAR count, selected size, and upper supported-size bits.
- Power-management extensions: power-budget capability list, data select, data fields, system allocated flag, Dynamic Power Allocation capability/status/control and per-substate allocations.
- Isolation and function extensions: ACS capability/control, PASID capability/control, ARI capability/control, routing enhanced capability list, and `RTR_DATA1`/`RTR_DATA2`.

The EPF2 block starts at `addressBlock: nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp` and exposes a complete endpoint-function macro family in this range. It includes:

- Standard PCI configuration header fields: vendor ID, device ID, command, status, revision ID, programming interface, subclass, base class, cache line, latency timer, header type/device type, BIST, BAR1-BAR6, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, max latency, vendor capability list, and writable adapter ID.
- Power-management capability/status fields: capability list, PM version, PME clock, device-specific init, auxiliary current, D1/D2 support, PME support, power state, no-soft-reset, PME enable/status, data select/scale, and bridge-extension bits.
- PCIe capability registers: PCIe capability list, capability metadata, device capability/control/status, link capability/control/status, second device/link capability/control/status, and reserved/status placeholders.
- Interrupt capability registers: same MSI/MSI-X groups as EPF1.
- SATA, vendor-specific, AER, TLP header/prefix log, BAR extension, power budget, DPA, ACS, PASID, ARI, and RTR groups mirroring the EPF1 later-capability layout.

The EPF3 block starts at `addressBlock: nbio_nbif0_bif_cfg_dev2_epf3_bifcfgdecp`. Within this chunk it covers:

- Standard PCI identity/header/resource fields from vendor ID through writable adapter ID.
- Power-management capability/status fields.
- Additional USB-like timing/config fields visible only in the EPF3 portion of this chunk: `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- PCIe capability, device/link capability/control/status, second-generation capability/control/status, MSI/MSI-X, SATA, vendor-specific, AER, TLP header/prefix log, and resizable BAR definitions through BAR6.
- The beginning of `PCIE_PWR_BUDGET_ENH_CAP_LIST`, containing only `CAP_ID__SHIFT` and `CAP_VER__SHIFT` before the chunk ends.

Important repeated field families include:

- PCI command/status bits for I/O, memory, bus mastering, special cycle, memory-write-invalidate, parity response, SERR, fast back-to-back, interrupt disable, capability list, target/master aborts, system error, detected parity, and DEVSEL timing.
- PCIe device capability/control/status fields for payload size, phantom functions, extended tags, endpoint L0s/L1 latencies, role-based error reporting, captured slot power, FLR, relaxed ordering, no-snoop, max read request, correctable/nonfatal/fatal/unsupported-request reporting, aux power, transactions pending, and second-generation options such as completion timeout, ARI forwarding, atomic ops, IDO, LTR, OBFF, ten-bit tags, and TLP prefix behavior.
- Link fields for max/current speed and width, ASPM/L0s/L1 behavior, clock power management, extended sync, link disable/retrain/common clock, bandwidth notification, equalization status, crosslink, and DRS-related status.
- AER fields for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal errors, MC blocked TLP, AtomicOp egress blocking, TLP prefix blocking, and poisoned TLP egress blocking.

## Control Flow

There is no runtime control flow inside this chunk. The only "control" behavior is indirect: C code can use the macros to compose values that are written into NBIO/PCIe configuration registers, or to decode values read from those registers.

The expected consuming flow is:

1. A source file includes `nbio_7_11_0_sh_mask.h` together with the matching `nbio_7_11_0_offset.h`.
2. Register helper macros paste or reference `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
3. Driver code performs read-modify-write, status polling, or direct writes through AMDGPU SOC15/MMIO/config-space accessors.
4. Hardware interprets the resulting bit patterns as PCIe endpoint configuration, capability, power, interrupt, BAR, routing, and error-reporting state.

No access ordering, locking, read-modify-write policy, reset sequencing, or error-handling behavior is visible in this header slice.

## State And Data Effects

This chunk has no mutable software state and performs no I/O by itself. Its constants describe mutable hardware state in NBIO/NBIF PCIe configuration space:

- Standard PCI identity, class, command/status, BAR, ROM, interrupt, and capability-list state.
- Power-management capability/status state and bridge-extension flags.
- PCIe device and link capability/control/status state, including power-management, ordering, tag, atomic operation, latency tolerance, OBFF, link training, and equalization fields.
- MSI/MSI-X interrupt capability state, including target addresses, data payloads, masks, pending bits, table descriptors, and PBA descriptors.
- SATA capability and indexed data-port state.
- Vendor-specific extended capability scratch state.
- AER status/mask/severity/control/logging state for both correctable and uncorrectable errors.
- Resizable BAR capability/control state for BAR1-BAR6.
- Power budget and DPA power-allocation state.
- ACS, PASID, ARI, and routing-related capability/control state.

Because this is generated macro data, the main effect of an incorrect constant is silent hardware misprogramming in consumers. A wrong shift or mask can make otherwise valid C code read, set, clear, preserve, or poll the wrong bits.

## Dependencies

- Direct in-tree include site for both the offset and shift/mask headers is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`.
- Display resource files include the matching `nbio_7_11_0_offset.h`, but not this shift/mask header directly in the local search window.
- The matching address/base-index definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`; this chunk supplies bit layouts only.
- Consumers depend on AMDGPU register helper macros and SOC15 accessors that expect exact generated token names.
- The numeric values are ASIC-generation-specific. Similar PCIe/NBIO symbols appear in neighboring NBIO headers, but those should not be treated as interchangeable with `nbio_7_11_0_sh_mask.h`.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Every shift and mask encodes an ASIC register contract.
- Macro spelling is part of the API. Token-pasting helpers can break at compile time if names change, and direct consumers can silently target the wrong endpoint if EPF suffixes are mixed.
- EPF1, EPF2, and EPF3 layouts are highly repetitive but not identical in this slice. EPF3 includes visible `SBRN`, `FLADJ`, and `DBESL_DBESLD` fields, while EPF2 in this chunk proceeds directly from PM status/control to PCIe capability list.
- The chunk starts mid-register and ends mid-register. Local completeness checks must not assume `DEVICE_CNTL2` for EPF1 or `PCIE_PWR_BUDGET_ENH_CAP_LIST` for EPF3 is fully visible here.
- Reserved fields and full-width masks are still part of the hardware data contract. Consumers should preserve reserved bits during read-modify-write unless an authoritative programming guide says otherwise.
- AER, MSI/MSI-X, ACS, PASID, ARI, DPA, and power-budget fields affect error handling, interrupt routing, isolation, addressing, and power behavior. Bitfield mistakes in these groups can have broad system effects despite being simple constants.
- Repeated BAR extension groups must keep BAR instance numbers aligned with their macro names. Mechanical deduplication would break the exported register namespace.
- Manual edits to generated headers risk divergence from the hardware register database and the matching offset header.

## Unresolved Cross-Chunk References

- Lines immediately before 44303 contain the earlier `BIF_CFG_DEV2_EPF1_0_DEVICE_CNTL2` shift definitions and the first masks for completion timeout, ARI, atomic ops, IDO, and LTR. This chunk starts at the `EMER_POWER_REDUCTION_REQUEST_MASK`, so the EPF1 `DEVICE_CNTL2` register is incomplete locally.
- The earlier EPF1 standard PCI, PM, PCIe capability, device capability/control/status, link capability/control/status, and device-capability-2 definitions are outside this range.
- Lines after 46752 complete `BIF_CFG_DEV2_EPF3_0_PCIE_PWR_BUDGET_ENH_CAP_LIST` with `NEXT_PTR__SHIFT` and all masks, then continue into EPF3 power-budget data, DPA, ACS, PASID, ARI, RTR, and later endpoint/function blocks.
- Register offsets, base indices, and any address-space routing details are outside this shift/mask chunk and must be resolved from `nbio_7_11_0_offset.h`.
- Actual runtime users of individual `BIF_CFG_DEV2_EPF1_0_*`, `BIF_CFG_DEV2_EPF2_0_*`, and `BIF_CFG_DEV2_EPF3_0_*` fields are not visible in this chunk. The chunk only proves the generated bitfield API exists.
- The generator or upstream register database that produced these macros is not visible here, so field-width intent, reserved-bit policy, and endpoint-function differences cannot be validated from this slice alone.
