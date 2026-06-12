# Chunk Research: chunk_1d97c955fc73_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 34512-36956

## Scope

This chunk is a generated-style AMD NBIO 7.11.0 shift/mask header slice. It contains C preprocessor constants for PCIe/NBIO register bit positions (`__SHIFT`) and masks (`_MASK`). It defines no functions, structs, enums, inline helpers, branches, loops, direct register access, or local runtime state.

The range starts in the middle of the `BIF_CFG_DEV0_EPF6_0_LINK_CNTL2` register group: only the final masks for `ENTER_MOD_COMPLIANCE`, `COMPLIANCE_SOS`, and `COMPLIANCE_DEEMPHASIS` are visible before the complete `LINK_STATUS2` group begins. It then completes the visible tail of the `DEV0_EPF6` endpoint-function block, covers a full generated `DEV0_EPF7` endpoint-function block from vendor ID through reset-time reporting, and begins the `DEV1_RC0` root-complex/bridge block. The range ends in the middle of `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY`, after shift definitions through `ECRC_ERR_SEVERITY`; the remaining severity shifts and all severity masks are in the following lines.

Visible address-block boundaries are:

- Tail of `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`, inferred from the `BIF_CFG_DEV0_EPF6_0_*` prefix already active at the start of the chunk.
- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, starting at line 35099.
- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, starting at line 36108.

## APIs And Data Defined

The API surface is the generated macro naming contract:

- `<REGISTER>__<FIELD>__SHIFT`: low bit index for a hardware field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

`BIF_CFG_DEV0_EPF6_0_*` content in this chunk covers the endpoint-function 6 tail:

- PCIe link-status-2 fields for de-emphasis, 8 GT/s equalization phase completion, link equalization request, RTM presence detection, crosslink resolution, downstream component presence, and DRS message receipt.
- MSI/MSI-X capability list, message control, address/data, extended data, mask, pending, and 64-bit variants.
- SATA capability and IDP index/data fields.
- PCIe vendor-specific extended capability header and scratch registers.
- Advanced error reporting capability, uncorrectable/correctable error status, masks, severity fields, ECRC/multi-header controls, TLP header logs, and TLP prefix logs.
- BAR enhanced capability and BAR1 through BAR6 capability/control fields.
- Power budget, dynamic power allocation, ACS, PASID, ARI, and readiness-time-reporting fields.

`BIF_CFG_DEV0_EPF7_0_*` repeats the endpoint-function layout for function 7:

- Standard PCI configuration-space style fields: vendor/device ID, command/status, revision/class/prog-interface, cache/latency/header/BIST, BAR1-BAR6, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor, power-management, SATA, MSI/MSI-X, PCIe, VSEC, AER, BAR, power-budget, DPA, ACS, PASID, ARI, and RTR capability groups.
- PCIe device/link capability/control/status fields include max payload/read-request sizing, FLR, error enables/status, ASPM/link training controls, link speed/width, link capability 2, link control 2, and link status 2.
- AER fields include uncorrectable status/mask/severity, correctable status/mask, first-error/ECRC controls, and raw TLP header/prefix capture dwords.

`BIF_CFG_DEV1_RC0_*` begins a root-complex/bridge-oriented block:

- Standard bridge configuration-space fields: vendor/device ID, command/status, revision/class/prog-interface, cache/latency/header/BIST, BAR1/BAR2, primary/secondary/subordinate bus numbers, I/O base/limit, secondary status, memory and prefetchable memory base/limit, upper prefetchable base/limit, high I/O base/limit, capability pointer, ROM base, interrupt line/pin, bridge control, and extension control.
- Power-management and PCIe capabilities: PMI capability/status, PCIe capability, device capability/control/status, link capability/control/status, slot capability/control/status, root control/capability/status, device/link/slot capability 2 and control/status 2.
- MSI, subsystem ID, MSI map, vendor-specific extended capability, virtual channel capability/control/status, VC0 and VC1 resource capability/control/status, device serial number, and the start of AER uncorrectable status/mask/severity groups.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is implied by how driver code will use these macros with register access helpers:

- Capability-list `CAP_ID`, `NEXT_PTR`, `CAP_VER`, and `NEXT_PTR` fields imply PCI/PCIe capability walking and extended-capability discovery outside this file.
- Command/control fields such as memory access enable, bus mastering, interrupt disable, PME enable, link disable/retrain, FLR initiation, ACS/PASID/ARI enables, DPA substate control, VC enable, and AER masks influence hardware behavior when consumers write the registers.
- Status fields such as link training, DL active, equalization completion, MSI pending, error status, slot/root status, VC negotiation pending, and RTR valid bits imply read or poll paths in consumers.
- Error status, mask, severity, TLP header log, and TLP prefix log fields imply an AER handling flow where software reads status/logs, applies masks/severity policy, and clears or reports errors according to PCIe semantics.
- BAR and bridge window fields imply configuration flows that size or program memory, prefetchable memory, and I/O apertures.

Those flows are not implemented here. This file only supplies numeric constants for code in other compilation units.

## State And Data Model

The represented state is PCIe/NBIO hardware register state:

- Identity and classification data: vendor/device IDs, revision/class/prog-interface fields, subsystem IDs, serial-number dwords, capability IDs, versions, and next pointers.
- Configuration enables and policy bits: command register bits, PME, interrupt disable, link power-management controls, max payload/read request sizes, FLR, atomic operation policy, IDO/LTR/OBFF, ACS controls, PASID, ARI function grouping, DPA substate control, and VC mappings.
- Link state: supported/current/target link speed, width, ASPM and exit latency fields, training and DL active status, equalization phase status, RTM presence, DRS, crosslink, and downstream component presence.
- Interrupt state: MSI/MSI-X address/data/mask/pending fields for endpoint functions and MSI/MSI-map fields for the root-complex block.
- Addressing and aperture state: BAR registers, BAR enhanced sizing controls, bridge bus numbers, I/O windows, memory windows, prefetchable windows, ROM bases, MSI/MSI-X table/PBA BAR indicators and offsets.
- Power and timing state: PCI PM capability/status/control, power budget data/select/capability, DPA latency and power-allocation fields, readiness-time reporting reset/DL-up/FLR/D3hot-to-D0 timings.
- Error and diagnostic state: AER uncorrectable/correctable status, masks, severity, first-error pointer, ECRC generation/check controls, multi-header controls, header logs, prefix logs, slot/root status, VC arbitration/resource status, and bridge/secondary status error bits.

The macros do not encode access type, reset values, write-one-to-clear behavior, destructive-read behavior, reserved-bit write policy, ordering requirements, or firmware ownership.

## Dependencies

- Register address, base-index, and address-block decode definitions are outside this chunk, likely in companion NBIO 7.11.0 offset/header files or other generated sections.
- Runtime consumers are expected to use AMDGPU register helpers and token-pasted field macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or ASIC-specific register tables. Those helpers are not present here.
- PCI/PCIe semantic interpretation depends on standard PCI configuration-space rules and PCIe capability/AER/ACS/PASID/ARI/VC specifications. This header only exposes bit layouts.
- `DEV0_EPF6`, `DEV0_EPF7`, and `DEV1_RC0` prefixes denote distinct hardware functions/blocks. Consumers must select the correct prefix for the targeted endpoint function or root-complex port.
- The `addressBlock:` comments identify generated decode blocks but not actual bus, device, function, offset, or MMIO access paths.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong shift or mask can compile cleanly while programming the wrong hardware bit, especially for bridge windows, BAR sizing, link control, FLR, MSI/MSI-X, ACS/PASID/ARI, VC, and AER fields.
- Boundary truncation is present at both ends. The first visible lines are only tail masks for `BIF_CFG_DEV0_EPF6_0_LINK_CNTL2`, and the last visible lines are only partial `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY` shifts.
- Repetition is intentional. `EPF6` and `EPF7` have near-identical capability layouts, and `DEV1_RC0` shares many PCIe field patterns while representing a bridge/root-complex block. Manual deduplication or prefix substitution would be risky.
- Hardware fields named `*_MASK` generate macros ending in `_MASK_MASK`, for example AER mask-register fields. This spelling is part of the generated API and should not be normalized manually.
- Full-register masks such as `0xFFFFFFFFL` are used for address, scratch, log, pending, and data dwords. Changing literal width or suffix could affect packing and type behavior in helper macros.
- Status, clear, mask, severity, and reserved fields need external access semantics. The presence of a mask macro does not mean a field is writable or safe to preserve during read-modify-write.
- Bridge aperture and BAR fields are packed across low/high registers. Consumers must combine them according to PCI bridge rules rather than interpreting each macro in isolation.
- AER, link training, FLR, DPA, power-budget, and readiness-timing fields can affect reset, power management, and error recovery paths that likely coordinate with firmware and platform policy outside this header.

## Unresolved Cross-Chunk References

- Lines before 34512 contain the beginning of `BIF_CFG_DEV0_EPF6_0_LINK_CNTL2`, including its comment and shift definitions. This chunk only includes the final masks for that register.
- Lines after 36956 continue `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY`, including the remaining shifts and all masks, followed by additional root-complex AER fields.
- Complete `DEV0_EPF6` context begins before this chunk; only its tail from link status 2 through RTR is visible here.
- Complete `DEV1_RC0` context continues after this chunk; only the beginning through partial AER severity is visible here.
- Register offsets, base addresses, reset values, access permissions, enumerated field values, and driver call sites are outside this line range.
