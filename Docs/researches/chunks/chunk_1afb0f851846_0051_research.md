# Chunk Research: chunk_1afb0f851846_0051

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 121505-123929

## Scope

This chunk is part of a generated AMD NBIO 7.2.0 ASIC register shift/mask header. It exposes preprocessor constants only; there are no functions, structs, enums, storage definitions, or executable statements.

The visible API follows the generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The line window contains 2,425 source lines with 2,164 `#define` macros. The chunk starts with trailing mask definitions for `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS`, covers the end of the `BIFPLR4_1` CCIX/ESM capability area, then enters `addressBlock: nbio_pcie0_bifplr5_cfgdecp` and defines the beginning of the `BIFPLR5_1` PCI/PCIe configuration-space bitfields through part of lane 8 margining status.

## API Surface

The macros are register-field APIs for low-level AMD GPU driver code that packs values into MMIO/config-space registers or decodes readback values. Consumers are expected to combine values with the matching `__SHIFT` and `_MASK` constants.

Major visible groups:

- `BIFPLR4_1` tail: trailing lane 15 margining status masks, CCIX capability/header fields, CCIX ESM required/optional capability, ESM status/control, per-lane ESM equalization presets for lanes 0-15 at 20GT and 25GT, plus `PCIE_CCIX_TRANS_CAP` and `PCIE_CCIX_TRANS_CNTL`.
- `BIFPLR5_1` conventional PCI bridge config fields: vendor/device ID, command/status, revision/class/prog-interface, cache/latency/header/BIST, subordinate bus and I/O/memory/prefetchable windows, capability pointer, ROM base address, interrupt line/pin, bridge control, and extended bridge control.
- `BIFPLR5_1` PM/MSI/SSID/MSI-map capability fields: power-management capability/status-control, MSI message control/address/data fields, SSID capability, and MSI mapping capability.
- `BIFPLR5_1` PCI Express capability fields: PCIe capability list/header, device/link/slot/root capability-control-status families, and the second-generation device/link/slot capability-control-status registers.
- `BIFPLR5_1` vendor, virtual-channel, serial-number, and AER capability fields: vendor-specific enhanced capability headers/payload, VC port/resource capability-control-status registers, device serial number DWORDs, uncorrectable/correctable AER status/mask/severity/control, header logs, root error command/status, error source ID, and TLP prefix logs.
- `BIFPLR5_1` secondary PCIe and lane equalization fields: link control 3, lane error status, and per-lane equalization controls for lanes 0-15.
- `BIFPLR5_1` ACS, multicast, L1 PM, and DPC capability fields: access-control service capability/control, multicast capability/control/address/receive/block/overlay registers, L1 PM substate capability/control, and downstream port containment capability/control/status/error-source/RP-PIO log registers.
- `BIFPLR5_1` ESM and data-link feature fields: ESM capability list/header/status/control/capability registers 1-7, data link feature capability/status, and related enhanced capability list entries.
- `BIFPLR5_1` 16GT PHY fields: 16GT capability/control/status, parity mismatch status, and per-lane 16GT equalization presets for lanes 0-15.
- `BIFPLR5_1` margining fields: enhanced margining capability list, port capability/status, and per-lane margining control/status fields visible for lanes 0-8. Lane 8 status is incomplete at the chunk end.

## Control Flow

There is no software control flow in this chunk. The observable sequencing model is encoded as hardware bitfields:

- PCI/PCIe capability traversal fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` define linked capability structures, but traversal is performed by code outside this header.
- Command/control fields such as `IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, link controls, slot controls, root controls, ACS controls, multicast controls, DPC controls, ESM controls, and margining lane controls represent hardware state changes when written by consumers.
- Status fields such as `INT_STATUS`, `CAP_LIST`, link status, slot status, root status, AER status, DPC status, ESM status, data link feature status, parity mismatch status, and margining status provide readback points that external driver control flow may poll or decode.
- Per-lane equalization and margining groups are regular generated repetitions. The chunk itself does not provide loops or helpers over lanes; consumers must map lane numbers to the corresponding macro names or use generated register metadata elsewhere.

## State Exposed

The chunk exposes bit positions and masks for these hardware state categories:

- PCI identity and bridge routing state: IDs, revision/class codes, bus numbers, I/O and memory windows, prefetchable upper/lower ranges, ROM base, interrupt routing, and bridge control flags.
- PCI command/status state: I/O and memory access enables, bus mastering, parity/SERR controls, interrupt disable/status, capability list presence, speed capability, transaction aborts, parity errors, and detected errors.
- Power-management and MSI state: PM capability version/PME support, power state, PME enable/status, MSI enable/multi-message/64-bit/vector-mask controls, MSI address/data payload fields, and MSI map enable/fixed/base address fields.
- PCIe link/device/root/slot state: max payload, phantom functions, extended tags, error reporting enables, relaxed ordering, no-snoop, max read request size, function-level reset, link speed/width, ASPM, retraining, common clock, bandwidth management, slot power/attention/hotplug fields, root error enables, PME requestor/status, and second-generation capability/control/status fields.
- Error-reporting state: AER uncorrectable/correctable status, masks, severity, first error pointer, ECRC controls, root error command/status, requester/source IDs, TLP header logs, TLP prefix logs, DPC trigger/reason/status, and RP PIO status/mask/severity/sys-error/exception/log registers.
- Lane/link-training state: lane error status, per-lane equalization presets and coefficients, 16GT link status and parity mismatch registers, and CCIX/ESM per-lane 20GT/25GT equalization controls.
- Power and protocol extension state: L1 PM substate capabilities and timers, ACS capability/control bits, multicast windows and block masks, VC arbitration/resource controls, data link feature exchange fields, and ESM data-rate/calibration/control/capability fields.
- Margining state: port readiness/software readiness, lane receiver number, margin type, usage model, margin payload, and corresponding status readback fields.
- Reserved bits: many fields are explicitly named `RESERVED` or cover unspecified portions of standard capability layouts. These define layout masks, not necessarily safe writable fields.

## Dependencies

This header chunk has no direct includes or type dependencies. Its dependencies are implicit:

- The C preprocessor, because all APIs are macros.
- Companion NBIO register-offset headers for the actual addresses. This `_sh_mask.h` file only defines field positions and masks.
- AMD DRM/NBIO register access helpers that apply masks and shifts when reading or writing device registers/config space.
- PCI/PCIe, CCIX/ESM, AER, DPC, L1 PM, ACS, VC, MSI, and lane-margining specifications or ASIC register metadata for legal values, reset values, side effects, and write ordering.
- Adjacent chunks in the same generated file for incomplete register groups at the boundaries and for the remainder of the `BIFPLR5_1` address block after lane 8 margining status.

## Risks

- Partial boundary at the start: lines 121505-121508 contain only trailing masks for `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS`; the matching section comment and shift definitions are in the previous chunk.
- Partial boundary at the end: lines 123925-123929 define only the shift fields for `BIFPLR5_1_LANE_8_MARGINING_LANE_STATUS`; its masks and later lane margining definitions continue in the next chunk.
- Width mistakes are easy because some fields are one bit, others span multi-bit ranges, and some capability fields use full 16-bit or 32-bit masks. Consumers should use the masks rather than infer widths from names.
- Reserved-bit writes are hazardous. The header exposes masks for layout completeness, but it does not indicate which reserved fields must be preserved as read-modify-write.
- Status/control semantics are not encoded. Clear-on-write, write-one-to-clear, sticky error, polling timeout, and posted-write ordering rules must be resolved outside this chunk.
- Repeated lane macros invite copy/paste errors. Equalization and margining definitions differ by lane number but otherwise have similar fields and masks.
- Generated-header drift is a risk. Similar names may exist for other NBIO/BIFPLR revisions; mixing `BIFPLR4_1`, `BIFPLR5_1`, or other ASIC revision constants can silently target the wrong register layout.

## Unresolved Cross-Chunk References

- `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS`: only trailing mask definitions are visible in this chunk; the register comment and shift definitions are outside the requested range.
- `BIFPLR5_1_LANE_8_MARGINING_LANE_STATUS`: only the section comment and shift definitions are visible; mask definitions and subsequent lane margining blocks are outside the requested range.
- The rest of `addressBlock: nbio_pcie0_bifplr5_cfgdecp` continues after line 123929, so later `BIFPLR5_1` registers are not covered here.
- Register addresses, accessors, reset values, legal field enumerations, and side-effect rules are not present in this `_sh_mask.h` chunk and must be resolved from companion generated headers, hardware documentation, or driver code using these macros.
