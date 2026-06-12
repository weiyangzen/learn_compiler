# Chunk Research: chunk_af867b624169_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 22056-24444

## Scope

This chunk is a generated AMD NBIO 7.0 shift/mask header segment. It contains only C preprocessor constants and register/address-block comments: 2,181 visible `#define` entries, split into 1,088 `__SHIFT` constants and 1,093 `_MASK` constants. There are no functions, structs, enums, conditionals, loops, includes, or executable statements in the requested range.

The range starts inside the tail of `BIFPLR3_0_PCIE_ESM_CAP_1`, showing only the final `ESM_10P4G` through `ESM_10P9G` masks. It then completes `BIFPLR3_0_PCIE_ESM_CAP_2` through `BIFPLR3_0_PCIE_ESM_CAP_7`, crosses into `addressBlock: nbio_pcie0_bifplr4_cfgdecp`, covers the full visible `BIFPLR4_0` PCI/PCIe root-port configuration and extended capability mask surface, then crosses into `addressBlock: nbio_pcie0_bifplr5_cfgdecp`. The chunk ends at the first shift definition in `BIFPLR5_0_PMI_CAP`, before the rest of that register's fields and masks.

## APIs And Exported Surface

The exported API is a macro namespace for hardware register bitfield encoding and extraction. The local convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the packed register mask, usually with an `L` integer suffix.

The visible `BIFPLR3_0` portion is limited to PCIe ESM capability bitmaps. It finishes `PCIE_ESM_CAP_1` masks and defines `PCIE_ESM_CAP_2` through `PCIE_ESM_CAP_7`, mapping one-bit ESM speed/point fields such as `ESM_11P0G` through `ESM_28P0G` onto consecutive bit positions.

The `BIFPLR4_0` section is the main API surface in this chunk. It defines standard PCI bridge configuration fields and PCIe capability fields for a root-port-like block, including:

- Standard PCI config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class code fields, cache/latency/header/BIST fields, bus numbering, I/O and memory window base/limit registers, secondary status, interrupt line/pin, bridge control, and extended bridge control.
- Power management and PCIe base capabilities: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, slot/root capability/control/status fields, and capability version/next-pointer metadata.
- PCIe capability 2 fields: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2`.
- MSI and identification capabilities: MSI message control/address/data registers, subsystem ID capability fields, and MSI mapping capability/address fields.
- PCIe extended capability families: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, lane equalization controls for lanes 0-15, ACS, multicast, L1 PM substate, DPC, root-port PIO error reporting, and ESM capability/control/status bitmaps.

The `BIFPLR5_0` portion begins the next root-port configuration namespace. In this chunk it covers the standard bridge/configuration fields from `VENDOR_ID` through `PMI_CAP_LIST`, and only the opening `BIFPLR5_0_PMI_CAP__VERSION__SHIFT` before the line range ends.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and follows the generated hardware register layout:

1. Finish a prior `BIFPLR3_0` ESM capability register and continue the BIFPLR3 ESM bitmap sequence.
2. Enter the `nbio_pcie0_bifplr4_cfgdecp` address block and enumerate standard PCI bridge configuration registers.
3. Enumerate PCIe capability, MSI, PCIe extended capability, AER, secondary PCIe, lane equalization, ACS, multicast, L1 PM substate, DPC, root-port PIO, and ESM registers for `BIFPLR4_0`.
4. Enter the `nbio_pcie0_bifplr5_cfgdecp` address block and begin another similar PCI bridge configuration namespace.

Runtime behavior is supplied entirely by consumers elsewhere in the AMDGPU driver. Those consumers include this generated header, combine these masks and shifts with matching register address definitions, and perform MMIO or PCI config-space read/modify/write operations.

## State And Data Model

This chunk does not allocate or mutate software state. It describes packed hardware state in PCI/PCIe root-port configuration and extended capability registers.

Visible state domains include:

- PCI bridge decode and transaction state: I/O enable, memory enable, bus mastering, parity/SERR controls, interrupt disable, bus numbering, I/O windows, memory windows, prefetchable windows, bridge resets, VGA/ISA decode, and port-80 enable.
- PCI and PCIe status state: interrupt status, capability-list presence, parity and abort status, master data parity, link training, negotiated speed/width, slot presence/attention/power indicators, root error status, and DPC status.
- Power management state: PME support, D-state support, power-state selection, PME enable/status, data select/scale, bus power enable, and auxiliary current metadata.
- PCIe device/link control state: payload size, read request size, relaxed ordering, no-snoop, auxiliary power PM, corrected/non-fatal/fatal error reporting enables, FLR initiation, ASPM controls, common clock, retrain link, link disable, bandwidth interrupt enables, target link speed, compliance controls, equalization controls, and selectable de-emphasis.
- Error reporting state: AER uncorrectable/correctable status, masks, severity, first-error pointer, ECRC/multiple-header/TLP-prefix support and enables, root error command/status/source ID, and root-port PIO status/mask/severity/sys-error/exception fields.
- PCIe topology/feature state: virtual channel arbitration/resource controls, ACS capability/control bits, multicast addressing/blocking/overlay fields, L1 PM substate timing and enable fields, DPC trigger/interrupt/error-source fields, lane equalization controls for lanes 0-15, and ESM capability bitmaps.

By naming convention, fields containing `STATUS`, `CAP`, `ERR`, `LINK_STATUS`, `LANE_ERROR`, `HDR_LOG`, `PREFIX_LOG`, or source IDs are likely status/reporting or capability metadata. Fields containing `CNTL`, `CTRL`, `MASK`, `SEVERITY`, `CMD`, `EN`, `INITIATE_FLR`, `RETRAIN_LINK`, or reset/decode terms are likely control or policy fields. The header itself does not encode access permissions, reset values, write-one-to-clear behavior, timing requirements, or firmware ownership.

## Dependencies

- The include guard, generator banner, and surrounding file context are outside this chunk.
- Matching NBIO register offset/address macros are not present in this sh/mask slice. Consumers need the companion generated offset headers or register tables for actual register addresses.
- The constants are intended for Linux AMDGPU/NBIO code using common register access helpers that apply masks and shifts to packed hardware values.
- Semantic interpretation depends on PCI, PCI Express, AMD NBIO, AER, ACS, DPC, L1 PM substate, multicast, virtual channel, and ESM hardware specifications.
- No local function, type, or variable symbols are referenced from this chunk; dependencies are macro-name compatibility and numeric fidelity.

## Risks And Review Notes

- Numeric fidelity is the central invariant. A one-bit shift or mask error can silently program the wrong PCIe control bit or misread status/capability data while still compiling cleanly.
- This is generated hardware metadata. Manual edits are high risk unless synchronized with the source register database and companion address headers.
- `BIFPLR3_0`, `BIFPLR4_0`, and `BIFPLR5_0` have very similar register naming patterns. Prefix mix-ups can compile if the wrong namespace has a same-shaped field, but would target a different root-port block.
- ESM capability registers are dense one-bit speed/point bitmaps. The pattern is easy to audit mechanically, but copy/generator drift in a single `ESM_*` suffix, shift, or mask would be hard to catch by type checking.
- Operationally sensitive control fields are visible, including `INITIATE_FLR`, `RETRAIN_LINK`, `LINK_DISABLE`, bridge reset, error masks/severity, DPC control, ACS control, L1 PM substate control, and ESM control. Incorrect consumers can alter live PCIe link behavior, error handling, isolation, or power management.
- Several status/error registers may have hardware-specific write semantics, especially AER, DPC, PIO, and PCI status fields. This header does not distinguish read-only, write-one-to-clear, sticky, or firmware-owned bits.
- The line range begins and ends mid-register, so local shift/mask pairing checks will report false incompleteness for `BIFPLR3_0_PCIE_ESM_CAP_1` and `BIFPLR5_0_PMI_CAP` unless adjacent chunks are included.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of `BIFPLR3_0_PCIE_ESM_CAP_1`, including its register comment, all shifts, and earlier masks through `ESM_10P3G`.
- Earlier chunks: likely define previous `BIFPLR3_0` PCI/PCIe configuration and ESM capability context, plus file-level include guard and generation metadata.
- Next chunk: completes `BIFPLR5_0_PMI_CAP` with remaining shifts and all masks, then continues the `BIFPLR5_0` PCIe capability map.
- Companion generated headers: needed for register offsets, base addresses, and any index/instance mapping corresponding to these `BIFPLR*_0` field macros.
- Driver source users: required to determine which visible fields are actually read, written, preserved in read/modify/write sequences, or owned by firmware/hardware rather than software.
