# Chunk Research: chunk_15a194a0dbe2_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 85551-87978

## Scope

This chunk is a data-only slice of the generated AMD NBIO 7.2.0 shift/mask header. It contains C preprocessor constants for bit shifts and masks used to access fields in PCIe/NBIO configuration registers. There are no functions, structs, enums, inline helpers, or executable statements in the requested range.

The range starts in the middle of `BIFPLR5_0_PCIE_RP_PIO_SEVERITY`, covers the remainder of the `BIFPLR5_0` PCIe root-port/register block through CCIX transport capability/control fields, then crosses into a new address block comment, `nbio_pcie0_bifplr6_cfgdecp`, at line 86734. From there it defines the beginning and most of the PCIe bridge/root-port style `BIFPLR6_0` field masks through the first five shift definitions of `BIFPLR6_0_PCIE_L1_PM_SUB_CAP`.

The chunk has 2,163 visible `#define` lines: 1,056 with `BIFPLR5_0` prefixes and 1,107 with `BIFPLR6_0` prefixes. Its macro API follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask, usually as an `L`-suffixed hex literal.

## APIs And Data Defined

The public API surface is the set of preprocessor constants consumed together with `nbio_7_2_0_offset.h` register-address macros. In this chunk, the visible `BIFPLR5_0` field groups include:

- Root-port PIO error severity, system error, exception, TLP header log, and TLP prefix log fields for config, I/O, and memory unsupported-request/completer-abort/completion-timeout status classes.
- PCIe ESM capability headers, status/control, and `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`, which expose per-speed ESM support bits from `ESM_8P0G` through `ESM_28P0G`.
- Data Link Feature and 16 GT PHY capability/control/status fields, including link equalization request/vector fields and parity mismatch status.
- Repeated per-lane equalization controls for lanes 0-15 at 16 GT, margining controls/status for lanes 0-15, CCIX capability/header/ESM fields, and ESM per-lane equalization controls for 20 GT and 25 GT.
- CCIX optimized TLP format support and enable bits in `BIFPLR5_0_PCIE_CCIX_TRANS_CAP` and `BIFPLR5_0_PCIE_CCIX_TRANS_CNTL`.

The `BIFPLR6_0` section begins a new PCIe configuration block and defines field masks for:

- Standard PCI configuration identity and command/status fields: vendor/device IDs, command, status, revision/class code, cache line, latency, header type, BIST, bus numbers, I/O and memory base/limit windows, ROM base, interrupt line/pin, and bridge controls.
- Capability-list blocks for vendor capability, power management, PCIe capability, MSI, SSID, MSI map, vendor-specific enhanced capability, virtual channel, device serial number, advanced error reporting, secondary PCIe, ACS, multicast, and L1 PM substate capability.
- PCIe device/link/slot/root capability, control, and status registers, including PCIe 2.0 style `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2` fields.
- Advanced Error Reporting fields for uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header/TLP prefix logs, root error command/status, and error source IDs.
- Secondary PCIe link control, lane error status, lane 0-15 equalization controls, ACS capability/control, and multicast capability/control/address/receive/block/overlay fields.
- The first part of `BIFPLR6_0_PCIE_L1_PM_SUB_CAP`, ending before that register's remaining shift and mask definitions.

## Control Flow

This chunk has no runtime control flow. It influences behavior only when included C code compiles these constants into register read/modify/write sequences.

The typical consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes both `nbio/nbio_7_2_0_offset.h` and this `nbio/nbio_7_2_0_sh_mask.h`.
2. Register-access macros such as `RREG32_SOC15`, `WREG32_SOC15`, or field-update helpers use `reg...` address macros from the offset header and `...__SHIFT`/`..._MASK` macros from this header.
3. The shift and mask constants are used to isolate, test, clear, or compose hardware register fields.

Any changed constant in this chunk can therefore redirect control indirectly by making later code interpret a hardware status bit incorrectly or program a capability/control bit in the wrong position.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe fields in stateful hardware registers.

State affected by consumers includes PCIe root-port PIO error reporting, ESM capability reporting and enablement, PCIe link equalization/margining state, CCIX/ESM capability and control state, PCI command/status behavior, bridge windows, power-management capability/control, MSI programming, virtual-channel resources, AER status/masks/severity, root error reporting, ACS controls, multicast controls, and L1 PM substate capabilities.

The mask/shift pairs are an invariant data contract. For a field value `v`, consumers generally clear with `~MASK`, shift with `SHIFT`, then combine with `MASK`. If the mask and shift disagree, compile-time code still builds, but the resulting MMIO access can corrupt adjacent fields or fail to observe the intended hardware state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes this header and the matching offset header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` defines the associated register addresses and base indexes, for example `regBIFPLR5_0_PCIE_ESM_CAP_*`, `regBIFPLR6_0_PCIE_UNCORR_ERR_STATUS`, and `regBIFPLR6_0_PCIE_L1_PM_SUB_CAP`.
- SOC15/NBIO register access macros and helper code outside this header combine offset macros with these field masks/shifts.
- Neighbor generated headers, including `nbio_7_0_*` and `nbio_7_7_0_*`, carry related register contracts for other NBIO versions; they can look similar but are not authoritative substitutes for this ASIC version.
- The PCIe specification semantics are visible through field names such as AER, ACS, MSI, VC, L1 PM substates, and bridge window controls, but the authoritative bit layout for this driver comes from the generated AMD register database reflected in this header.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. These constants should not be hand-normalized, renamed, or deduplicated; token-pasting and direct macro references depend on exact names.
- Boundary-local analysis is incomplete because this requested range begins and ends mid-register. `BIFPLR5_0_PCIE_RP_PIO_SEVERITY` starts before line 85551, and `BIFPLR6_0_PCIE_L1_PM_SUB_CAP` continues after line 87978.
- Repeated lane blocks must preserve lane numbers and speed suffixes. Copy/paste errors across lane 0-15, 16 GT/20 GT/25 GT, downstream/upstream, or transmit/receive preset fields would compile but describe the wrong hardware lane or speed.
- Error-status, mask, severity, system-error, and exception registers intentionally share many field names and bit positions. Automated duplicate detection must distinguish expected register-family repetition from accidental duplication.
- Width-sensitive fields such as PCIe command/status bits, bus numbers, BAR/window fields, AER logs, and multicast address masks use 16-bit or 32-bit masks. Changing literal width or suffixes could affect type promotion in macro expressions.
- Some fields are hardware status/log fields while others are controls. The header does not encode read-only, write-one-to-clear, sticky, or reserved-bit behavior; consumers must preserve those semantics when using the masks.

## Unresolved Cross-Chunk References

- Lines before 85551 contain the beginning of `BIFPLR5_0_PCIE_RP_PIO_SEVERITY`, including `CFG_UR_CPL__SHIFT` and `CFG_CA_CPL__SHIFT`.
- Lines after 87978 contain the rest of `BIFPLR6_0_PCIE_L1_PM_SUB_CAP`, including restore-time/power-on shift fields and all masks, followed by `BIFPLR6_0_PCIE_L1_PM_SUB_CNTL`, `BIFPLR6_0_PCIE_L1_PM_SUB_CNTL2`, and later registers.
- The offset header resolves addresses and base indexes for these fields, but absolute MMIO behavior also depends on SOC15 base-address tables and the specific NBIO instance selected by consuming code.
- Runtime paths that actually read, write, or interpret these fields are outside this chunk. The visible header alone cannot identify which of these generated register fields are actively used by the driver versus reserved for completeness.
