# Chunk Research: chunk_7f030fad118f_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 95338-97716

## Scope

This chunk is a generated-style register field mask and shift table for AMD NBIO 7.0 PCIe/BIFPLR configuration blocks. It contains only preprocessor constants: 2,180 `#define` entries and 197 comment markers over 2,379 lines. There are no C functions, structs, enums, inline helpers, storage definitions, or executable statements in this range.

The chunk begins in the tail of the `BIFPLR3_2` register set at a `BIFPLR3_2_PCIE_DPC_STATUS` mask line, continues through `BIFPLR3_2` DPC root-port PIO and ESM capability masks, then starts `// addressBlock: nbio_pcie0_bifplr4_cfgdecp` at line 95904 and defines most of the `BIFPLR4_2` PCI/PCIe configuration, extended capability, DPC, root-port PIO, and ESM field masks visible up to a partial `BIFPLR4_2_PCIE_ESM_CAP_7` block.

## APIs and Exports

The exported API surface is a large set of C preprocessor constants following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`: bit position or low bit of a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field.

These macros are intended to be consumed by AMDGPU/NBIO register access code together with register address macros defined in sibling ASIC register headers. Typical users combine them with read-modify-write helpers, field encode/decode helpers, or direct bit tests. This chunk supplies field layout only; it does not provide register offsets, typed wrappers, or accessors.

Primary exported register groups in this chunk:

- `BIFPLR3_2_PCIE_DPC_*`, `BIFPLR3_2_PCIE_RP_PIO_*`, and `BIFPLR3_2_PCIE_ESM_*` constants at lines 95338-95902.
- `BIFPLR4_2_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/header/BIST, bridge bus/window, interrupt, and bridge-control fields at lines 95905-96084.
- `BIFPLR4_2_PMI_*` power-management capability and status/control fields at lines 96086-96124.
- `BIFPLR4_2_PCIE_CAP`, device capability/control/status, link capability/control/status, slot, root, and second-generation PCIe capability fields at lines 96125-96447.
- `BIFPLR4_2_MSI_*`, `SSID_*`, `MSI_MAP_*`, vendor-specific capability, and virtual-channel capability/resource fields at lines 96448-96606.
- PCIe advanced error reporting fields, including uncorrectable status/mask/severity, correctable status/mask, advanced error capability/control, header logs, root error command/status, and error source ID at lines 96620-96823.
- PCIe secondary capability and per-lane equalization controls for lanes 0-15 at lines 96836-97000.
- ACS, multicast, L1 PM substates, DPC, root-port PIO, and ESM fields at lines 97001-97716.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order. That order mirrors PCI/PCIe configuration-space layout and extended capability sequencing:

1. Tail of the previous `BIFPLR3_2` DPC/root-port PIO/ESM capability block.
2. Start of the `BIFPLR4_2` address block and conventional PCI bridge header fields.
3. PCI PM capability, PCIe capability, MSI/SSID/MSI-map and vendor-specific capabilities.
4. PCIe virtual channel, device serial number, advanced error reporting, secondary capability, ACS, multicast, L1 PM substates, DPC, root-port PIO, and ESM capability blocks.

Any runtime behavior comes from external code that includes this header and applies the masks/shifts to hardware register values. The header itself is passive compile-time metadata.

## State and Data Model

The state represented here is hardware register state, not software state. The constants describe how callers should interpret or modify NBIO PCIe configuration register bits.

Important state categories visible in the chunk:

- PCI command/status state: I/O, memory, bus mastering, SERR, parity response, interrupt disable, device status, secondary status, bridge reset, and bridge windows.
- Power management state: PME support/enables/status, power state, data select/scale, auxiliary current, B2/B3 support, and bus power enable.
- PCIe device/link/slot/root state: payload size, read request size, relaxed ordering, no-snoop, error reporting enables, link width/speed/training, ASPM and clock management, slot events, root error routing, and capability version/type fields.
- Interrupt and identity state: MSI enable/count/address/data fields, subsystem IDs, MSI map enable/fixed/type/address fields, and device serial number fields.
- Error-reporting state: AER uncorrectable/correctable status, masks, severities, ECRC controls, first error pointer, root error command/status, error source ID, TLP header logs, and TLP prefix logs.
- Link tuning state: lane error status and per-lane equalization presets/hints for lanes 0-15.
- Isolation and routing state: ACS source validation, translation blocking, peer-to-peer redirect, upstream forwarding, egress control, and direct translated P2P fields.
- Multicast state: multicast group count/enable, base addresses, receive/block masks, untranslated block masks, and overlay BAR fields.
- Low-power substates: L1.1/L1.2 capability and enable bits, common-mode restore time, T_POWER_ON scale/value, and LTR L1.2 threshold fields.
- DPC and root-port PIO state: DPC trigger/control/status/source ID and root-port PIO status, mask, severity, sys-error, exception, header logs, implementation-specific log, and prefix logs.
- ESM capability state: ESM capability list/header/status/control and speed-bin capability bitmaps.

The `BIFPLR4_2_PCIE_ESM_CAP_1` through `CAP_7` macros are dense bitmaps where each bit represents support for a 0.1 GT/s-like speed bin naming convention from `8P0G` upward. The chunk ends before the `CAP_7` mask block is complete.

## Dependencies

This chunk depends only on the C preprocessor and its include context. It has no local `#include` directives and introduces no type dependencies.

External dependencies are implied:

- Register address definitions for matching `BIFPLR3_2_*` and `BIFPLR4_2_*` registers must exist elsewhere, likely in the paired `nbio_7_0_offset.h` or adjacent generated AMD ASIC register headers.
- Callers must use AMDGPU register read/write helpers and field helpers correctly. These macros do not encode access width, access permissions, reset values, write-one-to-clear semantics, or side effects.
- Consumers need PCI/PCIe capability semantics to interpret fields such as AER, ACS, DPC, VC, MSI, L1 PM substates, and ESM.

The line range is internally consistent with the wider generated naming scheme but is not standalone: it starts and ends mid-logical block.

## Risks and Edge Cases

- The chunk starts at line 95338 in the middle of `BIFPLR3_2_PCIE_DPC_STATUS`; the corresponding `DPC_TRIGGER_STATUS`, `DPC_TRIGGER_REASON`, and other shift/mask definitions are in an earlier chunk.
- The chunk ends at line 97716 after only the first two `BIFPLR4_2_PCIE_ESM_CAP_7` mask definitions. Remaining `CAP_7` masks and any following registers are in a later chunk.
- Because these are raw constants, incorrect use by callers can silently corrupt register fields. Multi-bit fields require both masking and shifting; single-bit fields still need proper write semantics from the hardware documentation.
- Some macro names intentionally include repeated words, for example `BIFPLR4_2_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`, because the register is itself a mask register and the field name ends in `_MASK`. This is awkward but consistent with generated register headers; ad hoc cleanup could break existing users.
- Many status fields may be sticky or write-one-to-clear in hardware, but that semantic is not represented here. Callers must not infer clear behavior from the presence of a `_STATUS_MASK` macro.
- Constants use `L` suffixes. On common kernel targets this is expected, but users should avoid assumptions about signedness beyond the established AMD register macro conventions.
- The address block name `nbio_pcie0_bifplr4_cfgdecp` suggests a specific PCIe/BIFPLR instance. Copying `BIFPLR4_2` masks to other BIFPLR instances is only safe when the corresponding register layout is identical.
- Generated headers can contain duplicate layouts across instances. Manual edits risk desynchronizing masks among `BIFPLR3_2`, `BIFPLR4_2`, and nearby instance blocks.

## Unresolved Cross-Chunk References

- Earlier chunk context is needed for the beginning of `BIFPLR3_2_PCIE_DPC_STATUS`; this chunk only includes the final `RP_PIO_FIRST_ERROR_POINTER_MASK` line before moving into `BIFPLR3_2_PCIE_DPC_ERROR_SOURCE_ID`.
- Earlier chunks likely contain the start of the `BIFPLR3_2` PCI/PCIe config block and address-block marker, plus address offset definitions in a separate header.
- Later chunk context is needed for the rest of `BIFPLR4_2_PCIE_ESM_CAP_7`; only shifts through `ESM_28P0G` and masks for `ESM_25P0G` and `ESM_25P1G` are visible here.
- Later chunks may define additional `BIFPLR4_2` ESM capability masks/registers or transition to another address block.
- Consumers and access semantics must be resolved from implementation files using these macros and from the paired offset/header definitions; no read/write paths are visible in this chunk.
