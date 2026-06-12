# Chunk Research: chunk_ee2293a0ca16_0042

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 99480-101890

## Scope

This chunk is a generated NBIO 7.7.0 shift/mask header slice for AMDGPU PCIe/NBIO registers. It contains only C preprocessor constants: paired `__SHIFT` and `_MASK` macros grouped under register-name comments. There are no functions, structs, enums, executable statements, or include-guard transitions in this range.

The range starts inside `BIFPLR5_0_SLOT_STATUS`, after that register's shift macros and first three mask macros, then runs through many complete `BIFPLR5_0_*` PCIe capability and port-register groups. It switches at line 101673 to `addressBlock: nbio_pcie1_bifp0_pciedir_p` and ends inside `BIFP0_1_PCIEP_ERROR_INJECT_TRANSACTION`, before that register's remaining shifts and all masks. The range contains 2,160 `#define` directives and 249 comment lines.

## APIs And Data Defined

- The public API surface is generated macro constants named like `BIFPLR5_0_<REGISTER>__<FIELD>__SHIFT`, `BIFPLR5_0_<REGISTER>__<FIELD>_MASK`, `BIFP0_1_<REGISTER>__<FIELD>__SHIFT`, and `BIFP0_1_<REGISTER>__<FIELD>_MASK`.
- These macros provide bit positions and masks for register addresses defined separately in `nbio_7_7_0_offset.h`. Consumers normally combine an offset macro such as a `regBIFPLR5_0_*` or `regBIFP0_1_*` address with these field macros through AMDGPU register helpers.
- Most masks are 32-bit hexadecimal constants with an `L` suffix. PCIe config-space capability/status fields often use 16-bit masks such as `0xFFFFL`; link, error, ESM, margining, and port-direct controls use wider 32-bit fields.
- The chunk exposes bit layout only. It does not define reset values, access permissions, legal enumerations, side effects, polling requirements, or required programming order.

Major visible register families:

- Root-port and PCIe capability registers for `BIFPLR5_0`: root control/cap/status, device capability/control/status 2, link capability/control/status 2, slot capability/control/status 2, MSI/MSI-X-related capability data, SSID, MSI map, vendor-specific capability headers, virtual-channel capability/resource controls, device serial number, AER capability/status/masks/severity/header logs, root error command/status/source ID, TLP prefix logs, and secondary PCIe enhanced capability fields.
- PCIe lane and access-control features: `PCIE_LINK_CNTL3`, lane error status, lane 0-15 equalization control, ACS capability/control, multicast capability/control/address/receive/block/overlay registers, and L1 PM substate capability/control registers.
- DPC and RP PIO error handling: DPC enhanced capability/header/capability/control/status/source-ID fields, RP PIO status/mask/severity/system-error/exception fields, RP PIO header logs, and RP PIO prefix logs.
- ESM, data-link feature, and high-speed PHY capability data: ESM capability list, ESM headers/status/control, large `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7` field sets, data-link feature capability/status, 16 GT capability/control/status, parity mismatch status, and lane 0-15 16 GT equalization controls.
- Lane margining: margining capability/status and lane 0-15 margining control/status fields for commands, payloads, timing/voltage selectors, sample reporting, error counts, and margining status.
- CCIX and ESM high-speed controls: CCIX capability list/header/capability, required and optional ESM capability/status/control, lane 0-15 ESM equalization controls for 20 GT/s and 25 GT/s, CCIX transition capability/control, and 32 GT link capability/control/status.
- Start of the `BIFP0_1` port-direct block: reserved/scratch registers, port control, TX requester ID, physical lane status, error control, RX control, RX expected sequence number, RX vendor-specific data/status, RX control 3, RX allocated credits for P/NP/CPL traffic classes, physical-layer error injection, and the first transaction-layer error injection shifts.

## Control Flow

There is no runtime control flow in this chunk. The consuming flow is compile-time macro expansion:

1. NBIO 7.7.0 code includes the paired offset header and this shift/mask header.
2. Driver code chooses an address macro for a NBIO/PCIe register.
3. Register helper macros or inline helpers use this chunk's `__SHIFT` and `_MASK` constants to pack write values, extract read fields, or perform read-modify-write updates.
4. The resulting MMIO/SMN or PCIe-config operation observes or mutates hardware state for root-port capabilities, link training, power management, error reporting/containment, ESM, margining, CCIX, TX/RX datapath behavior, and error injection.

Wrong constants here affect behavior indirectly. A bad shift moves a value into the wrong bit position, a bad mask can clear or preserve unrelated bits, and a wrong prefix can break token-pasted register accessors or silently target a similarly named field in a different port/block.

## State And Data Effects

- This header does not mutate software state by itself.
- The constants describe mutable hardware state for PCIe root-port configuration, hotplug/slot status, MSI routing data, AER/DPC/RP PIO error handling, virtual-channel and multicast controls, L1 substates, ESM capabilities, 16/20/25/32 GT link behavior, margining, CCIX transition handling, BIFP0_1 TX/RX datapath controls, credits, and error injection.
- Capability and status groups such as `*_CAP`, `*_STATUS`, `*_HDR_LOG*`, `*_PREFIX_LOG*`, `*_PARITY_MISMATCH_STATUS*`, `*_LANE_ERROR_STATUS`, and `*_CREDITS_ALLOCATED_*` are likely read/observe paths, though sticky or write-clear semantics are not represented here.
- Control groups such as `*_CNTL`, `*_CTRL`, `*_MASK`, `*_SEVERITY`, `*_SYSERROR`, `*_EXCEPTION`, `*_LINK_CNTL*`, `*_MARGINING_LANE_CNTL`, `*_ESM_CNTL`, `*_PCIEP_PORT_CNTL`, `*_PCIE_RX_CNTL*`, and `*_ERROR_INJECT_*` are likely write/update paths that can affect live link behavior.
- Repeated lane-indexed groups encode per-lane state for lanes 0-15. The macros do not enforce active link width, lane reversal, consistency across lanes, or sequencing between capability reads and control writes.
- Several fields gate sensitive behavior: SERR/PME/root error interrupt enablement, completion timeouts, atomic operations, ARI forwarding, LTR, OBFF, AER masks/severity, DPC trigger/interrupt controls, RP PIO exception handling, L1.1/L1.2 enables, equalization presets, margining commands, CCIX optimized TLP format, RX ignore/error handling, poisoned-TLP policy, DPC private triggers, and physical/transaction-layer error injection.

## Dependencies

- Direct include usage in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes both `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h`.
- The paired address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; this chunk's field macros are not independently useful without those register offsets and base-index definitions.
- Runtime semantics depend on AMDGPU NBIO register access helpers, PCIe/NBIO initialization and interrupt code, and hardware programming sequences outside this generated header.
- Related generated NBIO variants such as `nbio_7_2_0_sh_mask.h` define similar PCIe capability, DPC, ESM, margining, CCIX, and BIFP port-direct families, but field availability and prefixes differ by ASIC revision and port.
- Semantic validation depends on the hardware register database or generator that produced this file. The chunk alone cannot prove access type, reset values, reserved-bit policy, legal field values, self-clearing behavior, or write-one-to-clear behavior.

## Risks And Invariants

- Numeric fidelity is the primary invariant. These constants are hardware ABI data; one-bit drift in a shift or mask can silently corrupt PCIe/NBIO programming.
- Field pairs should normally have matching `__SHIFT` and `_MASK` macros with identical register and field prefixes. This chunk intentionally has incomplete pairs at both boundaries because it starts and ends inside register groups.
- Prefixes encode topology. Confusing `BIFPLR5_0` with another root-port prefix, or confusing `BIFP0_1` with another port-direct block, can compile while programming the wrong hardware block.
- Repeated lane groups must stay mechanically consistent across lane numbers and speed families. Copy/paste errors in lane 0-15 equalization or margining fields are high risk because many names differ only by lane index.
- Status and control fields share the same macro style. Callers need external documentation to know whether a bit is read-only, read/write, write-one-to-clear, sticky, self-clearing, or reserved.
- Error-path fields are safety-sensitive. AER masks/severity, root error reporting, DPC control/status/source ID, RP PIO masks/severity/syserror/exception, RX ignore controls, poisoned-TLP policy, and error injection registers can change fault containment and interrupt behavior.
- Link bring-up and signal-integrity fields are stability-sensitive. L1 substates, ESM, 16/20/25/32 GT equalization, lane margining, CCIX transition controls, RX/TX requester IDs, credits, and physical/transaction-layer injection fields should only be used in the sequence expected by the hardware.
- The file is generated and oversized. Manual edits are brittle and may desynchronize this shift/mask header from the paired offset/default headers, sibling NBIO revisions, or silicon source data.

## Unresolved Cross-Chunk References

- Lines before 99480 contain the start of `BIFPLR5_0_SLOT_STATUS`, including its register comment, all shift macros, and the first masks for `ATTN_BUTTON_PRESSED`, `PWR_FAULT_DETECTED`, and `MRL_SENSOR_CHANGED`. This chunk starts at `PRESENCE_DETECT_CHANGED_MASK`.
- Lines after 101890 contain the remaining `BIFP0_1_PCIEP_ERROR_INJECT_TRANSACTION` shifts for `ERROR_INJECT_TL_COMPLETER_ABORT` and `ERROR_INJECT_TL_COMPLETION_TIMEOUT`, all masks for that register, then subsequent BIFP0_1 registers such as `PCIEP_NAK_COUNTER` and `PCIE_LC_CNTL`.
- Register offsets, base indices, and any default/reset values are outside this chunk, primarily in `nbio_7_7_0_offset.h` and any related generated default headers.
- Runtime programming sequences for root-port setup, AER/DPC/RP PIO handling, MSI routing, VC/multicast setup, L1 PM substates, ESM/CCIX, link equalization, margining, RX/TX datapath controls, credits, and error injection are implemented outside this generated header.
- Access permissions, sticky/write-clear behavior, legal enumerations, reset values, and reserved-bit requirements are not visible in this chunk.
