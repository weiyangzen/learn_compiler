# Chunk Research: chunk_7caf4e4367e4_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 58567-61060

## Scope

This chunk is a generated NBIO 7.2.0 shift/mask header slice for PCI/PCIe configuration-space bitfields under `BIF_CFG_DEV0_*` endpoint-function register blocks. It contains only C preprocessor constants: `*_SHIFT` macros naming bit positions and `*_MASK` macros naming the corresponding bit masks.

The range starts inside `BIF_CFG_DEV0_EPF4_0_DEVICE_CNTL2`, after earlier `DEVICE_CNTL2` shift definitions that are outside the requested lines. It then completes the tail of the EPF4 capability block, covers the full `addressBlock: nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`, and enters `addressBlock: nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`. The final line stops inside `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL`, before the remaining EPF6 `DEVICE_CNTL` masks.

There are 2,116 visible `#define` lines in this range: 1,058 `*_SHIFT` macros and 1,058 `*_MASK` macros. By prefix, the chunk contains 786 EPF4 macros, 1,124 EPF5 macros, and 206 EPF6 macros.

## APIs And Data Defined

The API surface is a generated macro namespace consumed by AMDGPU/NBIO register access code. Each field generally appears as a pair:

- `BIF_CFG_DEV0_EPFx_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPFx_0_<REGISTER>__<FIELD>_MASK`

The EPF4 portion visible here covers late PCIe capability and extended capability fields:

- The visible tail of `DEVICE_CNTL2` covers completion timeout masks, ARI forwarding, AtomicOp requester/egress blocking, IDO request/completion, LTR, emergency power reduction, 10-bit tags, OBFF, and end-to-end TLP prefix blocking.
- `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2` define PCIe Gen3+ link-speed, compliance, deemphasis, equalization, retimer/presence, crosslink, downstream-presence, and DRS status fields.
- MSI and MSI-X capability macros define capability list fields, MSI enable/multiple-message/64-bit/per-vector/extended-message controls, message address/data fields, masks, pending bits, MSI-X table size/control, table BIR/offset, and PBA BIR/offset.
- Vendor-specific and AER extended capability macros define capability headers, VSEC ID/revision/length, scratch fields, uncorrectable/correctable error status, masks, severity, AER control, header logs, and TLP prefix logs.
- BAR enhanced capability macros define supported BAR size and control fields for BAR1 through BAR6.
- Power Budgeting, DPA, ACS, PASID, ARI, and TPH Requester macros define their capability headers and control/status tables. TPH steering table entries `PCIE_TPH_ST_TABLE_0` through `PCIE_TPH_ST_TABLE_63` are all present for EPF4, each with lower and upper 8-bit entry fields.

The EPF5 block is complete in this range. It starts at line 59500 with `addressBlock: nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp` and defines the same kind of field API for one PCI endpoint function:

- Standard PCI configuration header fields: vendor/device IDs, command/status bits, revision/class/prog-interface bytes, cache line, latency, header/BIST, six BARs, CardBus CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, and min/max latency.
- Vendor and power-management capabilities: vendor capability list, writable adapter ID, PMI capability/status-control, SBRN, FLADJ, and DBESL/DBESLD.
- PCIe capability fields: PCIe capability list/header, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X, VSEC, AER, BAR enhanced capability, Power Budgeting, DPA, ACS, PASID, ARI, and TPH Requester families. EPF5 also includes TPH steering table entries 0 through 63.

The EPF6 portion begins at line 60816 and covers only the early standard header and early PCIe capability fields:

- Vendor/device IDs, command/status, revision/class bytes, cache line, latency, header/BIST, BAR1 through BAR6, CardBus CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min/max latency, vendor capability list, writable adapter ID, PMI, SBRN, FLADJ, DBESL/DBESLD.
- `PCIE_CAP`, `DEVICE_CAP`, and the start of `DEVICE_CNTL`.

## Control Flow

There is no executable control flow in this chunk. The file contributes compile-time constants used by code that reads or writes NBIO PCI configuration registers.

The typical consuming flow is:

1. A driver source includes the matching NBIO offset and shift/mask headers for this ASIC generation.
2. Register helper macros use an offset macro from the offset header and a field macro from this header.
3. Callers shift values by `*_SHIFT`, mask them with `*_MASK`, and pass the resulting value to MMIO, indirect configuration, or register-update helpers.
4. Hardware state changes occur only when consumer code performs the actual register access.

The generated ordering mirrors the PCI capability and extended capability layout, but ordering is not itself runtime control flow. The main behavioral impact is indirect: an incorrect mask or shift causes later code to preserve, clear, set, or decode the wrong register bits.

## State And Data Effects

This chunk has no mutable software state, no functions, and no direct hardware reads or writes.

The constants describe hardware state fields for PCI endpoint functions 4, 5, and the start of 6 on NBIO 7.2.0. Consumers may use these fields to manipulate:

- PCI command/status enable bits, BAR aperture fields, interrupt routing metadata, and subsystem/device identity fields.
- PCIe device and link controls, including payload size, read request size, relaxed ordering, no-snoop, FLR, ASPM/common-clock, retrain, link speed/width, equalization, compliance mode, and Gen3+ link status.
- MSI/MSI-X state, including interrupt enablement, table/PBA placement, message address/data, mask, and pending state.
- AER state, including uncorrectable and correctable error reporting, masking, severity, ECRC controls, first-error pointer, header logs, and TLP prefix logs.
- ACS, PASID, ARI, TPH, DPA, and power-budget controls that affect isolation, address-space tagging, function numbering, request steering, dynamic power allocation, and advertised power data.

Because these fields are exposed as macros, token identity is part of the state contract: consumer macros can paste register and field names together, so spelling, instance numbers, and suffixes matter as much as numeric values.

## Dependencies

- The companion offset header for this ASIC/IP generation supplies register offsets. This file supplies only bit positions and masks.
- Consumers depend on C preprocessor token-pasting conventions used throughout AMDGPU register tables, commonly pairing `reg` names with `reg__field_MASK` and `reg__field__SHIFT`-style constants.
- Hardware semantics are defined by PCI/PCIe configuration-space specifications and AMD NBIO 7.2.0 register generation data. This chunk does not include reset values, access permissions, side-effect rules, or absolute addresses.
- Nearby EPF blocks in the same header are structurally repetitive. EPF4, EPF5, and EPF6 share many PCIe capability field names and masks, distinguished mainly by the `EPF4`, `EPF5`, or `EPF6` namespace prefix.
- Code using these macros must also know whether access is through normal PCI config space, indirect NBIO register access, or AMDGPU-specific register helpers; that path is outside this chunk.

## Risks And Invariants

- The primary invariant is exact generated bitfield fidelity. A single wrong mask or shift can silently program a different bit in PCIe/NBIO configuration space.
- Field pairs should remain consistent: for every visible `*_SHIFT`, the corresponding visible `*_MASK` should describe the same field width and location. This range has an equal count of shift and mask macros, but boundary checks must account for split register blocks.
- The chunk begins mid-register. `BIF_CFG_DEV0_EPF4_0_DEVICE_CNTL2` starts before line 58567, so analyses limited to this chunk will not see all of its shifts.
- The chunk ends mid-register. `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL` continues after line 61060 with the remaining masks for fatal/user/relaxed-order/max-payload/extended-tag/phantom/aux/no-snoop/read-request/FLR.
- Repeated EPF4/EPF5/EPF6 layouts are intentional. A duplicate-field or duplicate-mask detector should group by endpoint-function namespace and register name instead of treating repeated masks across EPFs as copy-paste errors.
- AER fields use sparse bit positions matching PCIe-defined error bits. Missing low-order bits in uncorrectable error status/mask/severity are intentional if they match the spec and generated source.
- TPH steering table entries are dense repeated tables. Off-by-one table numbering or a missing entry could compile but corrupt request steering for a subset of vectors.
- Some names encode spec terminology and generation quirks, including `END_END_TLP_PREFIX_BLOCKING` and `TPH_REQR_EXTND_TPH_REQR_SUPPORED`; consumers may depend on the generated spelling.

## Unresolved Cross-Chunk References

- Lines before 58567 contain the start of EPF4 `DEVICE_CNTL2`, including the shift macros for completion timeout, ARI, AtomicOp, IDO, LTR, emergency power reduction, and 10-bit tag fields.
- Lines after 61060 contain the rest of EPF6 `DEVICE_CNTL`, then the remaining EPF6 PCIe capability, MSI/MSI-X, AER, BAR, power, DPA, ACS, PASID, ARI, and TPH definitions if the EPF6 block follows the same generated pattern as EPF4/EPF5.
- Register offsets and base indices are not visible here; they must be resolved from the matching NBIO 7.2.0 offset header or generated register database.
- Reset values, access types, side effects, and whether fields are read-only, write-one-to-clear, write-one-to-set, or read/write are not encoded in this shift/mask header.
- Actual driver call sites that use these field macros are outside the chunk, so this report cannot prove which fields are actively programmed, only what compile-time API this slice exposes.
