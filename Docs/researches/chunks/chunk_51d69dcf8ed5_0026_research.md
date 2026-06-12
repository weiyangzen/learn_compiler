# Chunk Research: chunk_51d69dcf8ed5_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 61448-63846

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header slice. It contains only preprocessor constants and grouping comments for PCIe/NBIO register fields. There are no functions, structs, enums, executable statements, include directives, or local preprocessor conditionals in the requested range.

The range contains 2,174 `#define` lines: 1,088 `__SHIFT` macros and 1,086 `_MASK` macros. These constants define field bit positions and already-positioned masks for PCIe configuration-space style registers under `BIFPLR4_1_*` and `BIFPLR5_1_*`.

The range starts inside `BIFPLR4_1_PCIE_LANE_10_EQUALIZATION_CNTL`: line 61448 begins with the later shift definitions for that register, while its comment and first two shifts are in the previous chunk. The range ends inside `BIFPLR5_1_PCIE_ESM_CAP_4`: lines 63843-63846 define only the first four ESM data-rate support shifts, while the remaining shifts and all masks for that register continue in the next chunk.

## API Surface

The exported API is the macro namespace consumed by AMDGPU register access helpers. Each field generally has two constants:

- `REGISTER__FIELD__SHIFT`: the low bit position of `FIELD` inside `REGISTER`.
- `REGISTER__FIELD_MASK`: the mask for the field after it has already been shifted into its containing register.

Representative examples visible in this chunk:

- `BIFPLR4_1_PCIE_LANE_11_EQUALIZATION_CNTL__DOWNSTREAM_PORT_TX_PRESET__SHIFT` and `_MASK` describe PCIe lane equalization presets.
- `BIFPLR4_1_PCIE_ACS_CAP__P2P_REQUEST_REDIRECT__SHIFT` and `_MASK` describe Access Control Services capability bits.
- `BIFPLR5_1_COMMAND__BUS_MASTER_EN__SHIFT` and `_MASK` describe standard PCI command register bits for a BIFPLR5 function.
- `BIFPLR5_1_PCIE_UNCORR_ERR_STATUS__MALFORMED_TLP_ERR__SHIFT` and `_MASK` describe Advanced Error Reporting uncorrectable error status fields.
- `BIFPLR5_1_PCIE_ESM_CAP_1__ESM_8P0G__SHIFT` and `_MASK` describe Equalization Status Monitor data-rate capability bits.

The constants are intended for token-pasting register helper macros rather than direct string lookup. A consumer can combine a register token and field token to find the matching shift and mask. This makes the exact spelling of register and field names part of the API contract.

## Register Families Covered

The first visible part continues the `nbio_pcie0_bifplr4_cfgdecp` address block that begins before this range. It covers the tail of the BIFPLR4 PCIe capability map:

- Per-lane equalization controls for BIFPLR4 lanes 10-15, plus the tail of lane 10. Each lane exposes downstream/upstream TX preset and RX preset-hint fields.
- ACS enhanced capability list, capability bits, and control enables for source validation, translation blocking, peer-to-peer redirection, upstream forwarding, egress control, and direct translated peer-to-peer.
- Multicast capability/control/address/receive/block/overlay BAR registers.
- L1 PM Substates capability, control, and control2 fields for L1.1/L1.2 support, enable bits, common-mode restore time, LTR threshold, and power-on timing.
- Downstream Port Containment capability, control, status, and error source ID fields.
- Root Port PIO status, mask, severity, system error, exception, header log, implementation-specific log, and prefix log fields.
- PCIe ESM capability list, header, status, control, and ESM capability bitmap registers `CAP_1` through `CAP_7`, spanning rate bits from `ESM_8P0G` through `ESM_28P0G`.

At line 62246 the chunk switches to `// addressBlock: nbio_pcie0_bifplr5_cfgdecp`. The BIFPLR5 section starts from standard PCI configuration identity and bridge registers and proceeds through PCIe extended capabilities:

- Standard PCI identity and class/configuration registers: vendor ID, device ID, command, status, revision ID, program interface, subclass, base class, cache line, latency, header, and BIST.
- Bridge/resource registers: bus numbers, I/O base and limit, memory base and limit, prefetchable memory base/limit, upper prefetchable base/limit, high I/O base/limit, interrupt line/pin, bridge control, and secondary status.
- Power management, MSI, SSID, and MSI mapping capability registers.
- PCIe capability registers: device/link/slot/root capabilities, controls, and statuses, plus second-generation capability/control/status registers.
- Vendor-specific, virtual channel, device serial number, Advanced Error Reporting, secondary PCIe, lane error status, and lane equalization registers.
- ACS, multicast, L1 PM Substates, DPC, Root Port PIO, and ESM registers mirroring the BIFPLR4 tail section.

## Control Flow

There is no local runtime control flow. The comments group fields by register but do not affect compilation. Runtime behavior appears only when code elsewhere includes this header and uses these definitions in register access paths.

The expected external flow is:

1. Driver code selects a BIFPLR4 or BIFPLR5 register address from a companion generated address or offset header.
2. A register helper macro expands a register and field token into this header's `__SHIFT` and `_MASK` constants.
3. The helper reads, writes, or read-modify-writes the register using the mask and shift.
4. Hardware state changes in the PCIe/NBIO block, or a status/capability field is decoded from a hardware read.

This chunk does not define sequencing for link training, AER clearing, DPC handling, L1 PM transitions, multicast programming, ACS policy, ESM setup, or bridge-window configuration. It only supplies bitfield metadata for those flows.

## State And Semantics

The state represented here is hardware register layout, not software-owned storage. Each macro describes how to pack or unpack a named field in a 16-bit or 32-bit PCIe/NBIO register. Masks use C integer literals with an `L` suffix and are already aligned to their target bit positions.

Important hardware-state categories visible in the range:

- PCI command and status state, including I/O, memory, bus master, parity, SERR, interrupt disable, target/master abort, parity error, and capability-list bits.
- Bridge routing and resource-window state, including bus-number windows, memory windows, I/O windows, prefetchable memory windows, VGA/ISA forwarding, parity/SERR controls, and secondary-status bits.
- PCIe link/device state, including max payload, phantom functions, extended tags, endpoint L0s/L1 latency, ASPM, RCB, link disable/retrain, common clock, link speed, negotiated width, slot events, PME, CRS, LTR, OBFF, atomic operation support, IDO, EETLP, and emergency power reduction fields.
- Interrupt and power-management state, including PMI capability/status/control, MSI enable/count/address/data, SSID, and MSI mapping fields.
- Error-reporting state, including AER uncorrectable/correctable status/mask/severity, header logs, root error command/status, error source IDs, TLP prefix logs, DPC trigger/status fields, and Root Port PIO classification fields.
- PCIe isolation/resource features, including ACS and multicast capability/control/address/block/overlay fields.
- Link training and equalization state, including lane error status, per-lane equalization presets, link equalization requests, and ESM data-rate bitmaps.

Many fields are single-bit flags; others are multi-bit values such as payload size, request size, link speed, link width, power limits, latency scales, bus numbers, memory bases/limits, error source IDs, and ESM data-rate bitmaps. Correct consumers must treat `_MASK` values as positioned masks and shift raw field values by the paired `__SHIFT` before insertion.

## Dependencies

This chunk depends on the surrounding generated header for file-level structure, license, include guard, and the beginning and end of split register groups. The include guard and earlier `nbio_pcie0_bifplr4_cfgdecp` address-block comment are outside this range.

External dependencies are implicit:

- Companion NBIO 7.0 address/offset headers are required to know which MMIO or PCI configuration offsets correspond to these register names. This file only defines field positions and masks.
- AMDGPU register helper macros are expected to consume the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention through token pasting.
- Hardware register documentation or generated XML/source data is required for access semantics such as read-only, write-one-to-clear, sticky status, self-clearing, and reserved behavior. Those semantics are not encoded by shift/mask macros.
- Consumer code must select the matching BIFPLR4 or BIFPLR5 register namespace. The similarly shaped register families can compile with the wrong namespace if a caller mixes address and mask tokens from different blocks.

## Risks And Edge Cases

- The chunk begins mid-register at `BIFPLR4_1_PCIE_LANE_10_EQUALIZATION_CNTL`. A merged per-file analysis must recover the missing comment and the `DOWNSTREAM_PORT_*` shift definitions from the previous chunk.
- The chunk ends mid-register at `BIFPLR5_1_PCIE_ESM_CAP_4`. The rest of the `ESM_16P*`, `ESM_17P*`, and `ESM_18P*` shifts and all masks for that register are in the next chunk.
- Generated hardware headers are brittle under manual edits. A single incorrect shift or mask can silently corrupt PCIe configuration, link training, interrupt routing, AER/DPC handling, or power-management behavior.
- Masks do not encode access permissions. Status fields such as AER errors, DPC status, Root Port PIO status, PME status, and link status may be sticky, write-one-to-clear, or hardware-updated; incorrect generic writes could clear or preserve the wrong bits.
- Reserved fields are present in several PCIe capability/status registers. Consumers should preserve reserved bits unless an authoritative hardware sequence says otherwise.
- BIFPLR4 and BIFPLR5 sections repeat many register names with different prefixes. Copying a field from one prefix to the other may compile but can mismatch the selected register address.
- Bridge-window fields and base/limit high fields are split across registers. Consumers need paired register programming logic outside this chunk to avoid inconsistent I/O or memory decode windows.
- ACS, multicast, DPC, AER, L1 PM Substates, and ESM fields have policy and sequencing implications that are not represented here. The macros make fields addressable; they do not validate whether a combination is legal for a given ASIC or link state.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `BIFPLR4_1_PCIE_LANE_10_EQUALIZATION_CNTL`, including its grouping comment and the `DOWNSTREAM_PORT_TX_PRESET` and `DOWNSTREAM_PORT_RX_PRESET_HINT` shift definitions.
- Previous chunk: needed for the beginning of the `nbio_pcie0_bifplr4_cfgdecp` address block and earlier BIFPLR4 standard/PCIe capability registers.
- Next chunk: needed for the remainder of `BIFPLR5_1_PCIE_ESM_CAP_4`, including shifts after `ESM_16P3G` and all corresponding masks.
- Next chunk: needed for later BIFPLR5 ESM capability bitmap registers after `PCIE_ESM_CAP_4`.
- Outside this file: register addresses, reset/default values, generated source specifications, and all driver call sites that decide when these fields are read or written.
