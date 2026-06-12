# Chunk Research: chunk_a93e7e92f7f5_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`  
Line range: 16999-21120

## Scope

This chunk is a generated-style C preprocessor bitfield header segment for AMD BIF 5.1 PCIe/BIF registers. It contains 4,122 `#define` entries over 413 register macro families, split across:

- `D3F2_*`: tail of function 2 definitions, from `D3F2_PCIE_LC_SPEED_CNTL` through multicast capability/overlay BAR definitions.
- `D3F3_*`: complete function 3 coverage in this range, from indirect PCIe port index/data through PCIe link-control, PCI configuration, PCIe capabilities, AER, equalization, ACS, and multicast definitions.
- `D3F4_*`: beginning of function 4 coverage, from indirect PCIe port index/data through the start of conventional PCI configuration status fields.

The chunk starts mid-register-family: immediately before line 16999, `D3F2_PCIE_LC_LINK_WIDTH_CNTL` and `D3F2_PCIE_LC_N_FTS_CNTL` are being defined. It ends mid-function-family: line 21120 is `D3F4_STATUS__PARITY_ERROR_DETECTED__SHIFT`, followed by additional `D3F4_*` PCI configuration macros outside this chunk.

## APIs And Data Surface

The public API is entirely preprocessor constants. Each register field is represented by one or both of:

- `<register>__<field>_MASK`
- `<register>__<field>__SHIFT`

Consumers use these constants to extract or compose bitfields from 32-bit register values, typically by masking and shifting. The header does not define functions, structs, enums, storage, or inline helpers.

Main register groups visible here:

- PCIe port-indirect access: `PCIE_PORT_INDEX`, `PCIE_PORT_DATA`.
- PCIeP local registers: reserved/scratch/debug, port control, strap controls, BCH ECC, HPGI/hot-plug general interrupt fields.
- PCIe transmit path: TX control, requester ID, vendor data, outstanding non-posted request limits, sequence/replay timers, ACK latency, advertised/initial credits, credit status, FCU thresholds.
- PCIe receive path: RX control and error-ignore policy bits, expected sequence number, vendor status, PASID-related RX controls, allocated credits.
- Physical and transaction error injection: `PCIEP_ERROR_INJECT_PHYSICAL`, `PCIEP_ERROR_INJECT_TRANSACTION`.
- Link controller state/configuration: `PCIE_LC_CNTL` through `PCIE_LC_CNTL6`, bandwidth change control, training control, link width control, N_FTS control, speed control, CDR control, lane disable/corruption, forced equalization coefficients, best equalization settings, forced EQ request coefficients, and LC state history registers.
- Conventional PCI configuration fields: vendor/device ID, command/status, revision/class, cache/latency/header/BIST, bus numbering, IO/memory/prefetchable windows, bridge controls, interrupt line/pin, power management capability.
- PCIe capability fields: device/link/slot/root capabilities, controls, and statuses, including Gen3 equalization status and PCIe capability 2 controls.
- MSI, SSID, and MSI map capabilities.
- Extended PCIe capabilities: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, lane equalization controls, ACS, and multicast.

The `D3F2`, `D3F3`, and `D3F4` prefixes encode device/function-like register blocks. Many families are structurally identical between function instances, with only the prefix changing.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time macro lookup by other driver code.

Usage flow expected by consumers:

1. Select a register address from a companion offset/header file or indirect-index register family.
2. Read or prepare a 32-bit register value through AMDGPU/DRM MMIO or PCI config access helpers.
3. Apply `*_MASK` and `*__SHIFT` constants from this file to isolate, clear, or insert fields.
4. Write the value back where the hardware register is mutable.

This makes correctness dependent on exact symbolic names and bit positions matching the hardware register specification and matching companion address/register headers.

## State

The header itself carries no mutable software state. It describes hardware-visible state fields, including:

- Link state and history: `PCIE_LC_STATE0` through `PCIE_LC_STATE5` record current and previous LC states.
- Link speed/width state: current data rate, negotiated/current speed, negotiated width, link training, DL active, bandwidth-management/autonomous-bandwidth statuses.
- Equalization state: per-lane preset and hint fields for lanes 0-15, phase success flags, equalization complete/request bits, forced coefficient and best-FOM fields.
- Error state: PCI status errors, AER uncorrectable/correctable status/mask/severity, root error status/source IDs, header and TLP prefix logs, credit status and buffer halt status.
- Power/hot-plug state: PMI/PME status/control, HPGI status, slot status, presence detect, power fault, MRL/interlock status.
- ACS and multicast state: source validation, translation blocking, P2P redirect/egress controls, multicast group/address/receive/block/overlay fields.

Several fields are status or sticky-error indicators. Using their masks in write paths may require hardware-specific write-1-to-clear or reserved-bit handling defined outside this chunk.

## Dependencies

Direct dependencies are implicit rather than textual:

- Register address definitions must come from companion AMD ASIC register headers for BIF 5.1. This file only defines bit masks and shifts.
- Consumers depend on kernel/driver register access helpers outside this header to perform MMIO, indirect PCIe port access, or PCI config reads/writes.
- The naming convention must stay aligned with surrounding generated AMD headers and macros that likely compose field operations from `*_MASK` and `*__SHIFT`.
- The D3F2/D3F3/D3F4 repetition implies generated source data shared across multiple function instances. Cross-checking must compare against adjacent chunks for complete function blocks.

No standard library, kernel C API, or local function dependency is introduced in this chunk because it is pure macro data.

## Risks And Edge Cases

- Boundary truncation: the chunk begins after earlier `D3F2_PCIE_LC_LINK_WIDTH_CNTL` and `D3F2_PCIE_LC_N_FTS_CNTL` fields, so any per-register summary for D3F2 link-control must include prior lines. The chunk also ends before the full `D3F4` PCI config and PCIe capability definitions complete.
- Generated duplication risk: `D3F2`, `D3F3`, and `D3F4` blocks appear intentionally duplicated with prefix changes. A single bad generated mask/shift in one function instance can create subtle per-function behavior differences.
- Reserved fields are exposed as masks in places such as `DEVICE_STATUS2`, `LINK_CAP2`, slot capability/control/status 2, lane equalization control, and link control 3. Consumers must preserve reserved bits according to the hardware programming model.
- Error and status fields may be read-only, sticky, or write-1-to-clear. The macro names alone do not encode access semantics, so write code must rely on register documentation or existing driver patterns.
- Multi-bit field widths vary widely, from single-bit enables/status flags to full 32-bit payload/log registers. Incorrect shift/mask pairing can silently corrupt adjacent fields.
- PCIe capability fields follow standardized layouts, but these macros are vendor-prefixed function instances. Mixing `D3F2_*`, `D3F3_*`, and `D3F4_*` symbols against the wrong register address would produce valid C but wrong hardware behavior.
- Some names are terse or historically generated, for example `yTSx`, `FOM`, `FS_OTHER_END`, `LF_OTHER_END`, and `BCH_ECC`. Their exact semantics are not recoverable from this chunk alone.

## Unresolved Cross-Chunk References

- Lines before 16999 are needed to complete the `D3F2_PCIE_LC_LINK_WIDTH_CNTL` and `D3F2_PCIE_LC_N_FTS_CNTL` context that immediately precedes this chunk.
- Lines after 21120 are needed to complete the `D3F4` conventional PCI config, PCIe capability, AER, equalization, ACS, multicast, and likely subsequent function definitions.
- Companion address headers are needed to map these mask/shift families to concrete register offsets and access paths.
- Driver call sites are needed to determine which fields are read-only, writable, write-1-to-clear, strap-only, or safe for runtime modification.
- Hardware register-generation source, if present, is needed to validate whether duplicated D3F2/D3F3/D3F4 field sets are intentionally identical.
