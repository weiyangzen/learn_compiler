# Chunk Research: chunk_4d65099fcc72_0047

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 111826-114249

## Scope

This chunk is a generated AMD NBIO 7.2.0 register bitfield header slice. It contains only C preprocessor `#define` constants for register-field shifts and masks. There are no functions, structs, enums, branches, loops, runtime reads/writes, or local include directives in this line range.

The visible macro surface is mostly for PCIe bridge/root-port configuration registers under the `BIFPLR1_1_*` prefix. Near the end, the chunk starts the next address block, `nbio_pcie0_bifplr2_cfgdecp`, and begins `BIFPLR2_1_*` PCI bridge configuration-space fields. The chunk starts in the middle of `BIFPLR1_1_DEVICE_CNTL` and ends in the middle of `BIFPLR2_1_ROM_BASE_ADDR`.

## APIs And Exported Macros

The exported API is macro-based. Each hardware register field is represented by a pair of constants:

- `...__<FIELD>__SHIFT`: bit offset of the field within the register word.
- `...__<FIELD>_MASK`: mask selecting the field bits.

Major macro groups visible in this chunk:

- `BIFPLR1_1_DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, `ROOT_CNTL`, `ROOT_CAP`, and `ROOT_STATUS` at lines 111826-112010: PCIe device/link/slot/root capability, control, status, error enable, PME, link width/speed, hotplug, and power-management fields.
- `BIFPLR1_1_DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and reserved slot v2 registers at lines 112011-112141: PCIe extended capability fields for completion timeout, ARI, atomic operations, LTR, 10-bit tags, OBFF, link speed control/status, equalization status, DRS, and reserved slot fields.
- `BIFPLR1_1_MSI_*`, `SSID_*`, and `MSI_MAP_*` at lines 112142-112191: MSI capability list, MSI message control/address/data, subsystem ID capability, and MSI mapping capability fields.
- `BIFPLR1_1_PCIE_VENDOR_SPECIFIC_*` and `PCIE_VC_*` at lines 112192-112294: vendor-specific enhanced capability headers/scratch registers plus virtual channel capability, control, status, and VC0/VC1 resource capability/control/status fields.
- `BIFPLR1_1_PCIE_DEV_SERIAL_NUM_*` and `PCIE_ADV_ERR_RPT_*` at lines 112295-112521: device serial number fields and Advanced Error Reporting fields for uncorrectable/correctable status, masks, severity, first-error pointer, ECRC control, header logs, root error command/status, source IDs, and TLP prefix logs.
- `BIFPLR1_1_PCIE_SECONDARY_*`, `PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, and `PCIE_LANE_0..15_EQUALIZATION_CNTL` at lines 112522-112680: secondary PCIe capability fields, lane error status, and per-lane equalization control with downstream/upstream port transmitter presets.
- `BIFPLR1_1_PCIE_ACS_*`, `PCIE_MC_*`, and `PCIE_L1_PM_SUB_*` at lines 112681-112816: Access Control Services capability/control, multicast capability/control/address/receive/block/overlay BAR fields, and L1 PM Substates capability/control fields.
- `BIFPLR1_1_PCIE_DPC_*` and `PCIE_RP_PIO_*` at lines 112817-112986: Downstream Port Containment capability/control/status/error source plus Root Port PIO status, mask, severity, system-error, exception, header log, and prefix log fields.
- `BIFPLR1_1_PCIE_ESM_*` at lines 112987-113420: ESM capability list/header/status/control and ESM capability bitmaps for link-rate support, calibration, lane/preset support, reach, retimer, and quick-equalization behavior.
- `BIFPLR1_1_PCIE_DLF_*`, `DATA_LINK_FEATURE_*`, `PCIE_PHY_16GT_*`, and lane 16GT equalization fields at lines 113421-113552: Data Link Feature capability/status, 16GT PHY link capability/control/status, parity mismatch status, and per-lane 16GT equalization presets.
- `BIFPLR1_1_PCIE_MARGINING_*` and `LANE_0..15_MARGINING_LANE_*` at lines 113553-113855: PCIe lane margining capability/status plus per-lane margining control/status payload fields.
- `BIFPLR1_1_PCIE_CCIX_*`, `PCIE_CCIX_ESM_*`, `ESM_LANE_0..15_EQUALIZATION_CNTL_20GT`, `ESM_LANE_0..15_EQUALIZATION_CNTL_25GT`, and `PCIE_CCIX_TRANS_*` at lines 113856-114089: CCIX capability headers, ESM support/control/status, 20GT/25GT per-lane ESM equalization presets, and CCIX optimized TLP format capability/control.
- `BIFPLR2_1_VENDOR_ID` through the first field of `BIFPLR2_1_ROM_BASE_ADDR` at lines 114092-114249: start of the next address block, covering PCI bridge config-space identity, command/status, class/revision, header/BIST, bus numbering, I/O and memory windows, prefetchable memory windows, upper base/limit halves, capability pointer, and the first ROM base-address shift.

Consumers combine these masks and shifts with register-address definitions from companion headers and with AMDGPU register helper macros or inline code that performs read/modify/write and bit extraction.

## Control Flow

There is no executable control flow in this chunk. The logical flow is declarative and follows PCIe configuration-space and enhanced-capability ordering:

1. Continue standard `BIFPLR1_1` PCIe device-control fields from the previous chunk.
2. Define device, link, slot, and root status/control fields.
3. Define PCIe capability version 2 fields, MSI/SSID/MSI-map capabilities, vendor-specific and virtual-channel capabilities.
4. Define AER, secondary PCIe capability, per-lane equalization, ACS, multicast, L1 PM substates, DPC, and Root Port PIO fields.
5. Define ESM, Data Link Feature, 16GT PHY, lane margining, CCIX, 20GT/25GT ESM equalization, and CCIX transport fields.
6. Start the next `BIFPLR2_1` bridge configuration-space address block.

Runtime sequencing is external. For example, link training, AER interrupt handling, DPC recovery, lane equalization, ESM calibration, margining, and CCIX/ESM enablement must be implemented by driver code that includes this header; this chunk only supplies symbolic bit positions.

## State Model

The represented state is hardware register state, not C memory state. Key categories exposed by this chunk include:

- PCIe device/link/root/slot state: error enable/status bits, payload/read-request sizes, relaxed ordering, no-snoop, link speed/width, link training, hotplug, PME, and slot power/indicator fields.
- Extended PCIe device state: completion-timeout behavior, ARI forwarding, atomic operation support/control, ID-based ordering, LTR, 10-bit tags, OBFF, TLP prefix support, and DRS/link status.
- Capability-list state: MSI, SSID, MSI-map, vendor-specific, VC, serial number, AER, secondary PCIe, ACS, multicast, L1 PM, DPC, ESM, DLF, 16GT PHY, margining, CCIX, and CCIX transport capability headers all expose `CAP_ID`, `CAP_VER`, and `NEXT_PTR` style fields where applicable.
- Error and containment state: AER uncorrectable/correctable status/mask/severity, root error command/status, error source IDs, TLP prefix/header logs, DPC trigger/reason/interruption bits, and Root Port PIO status/mask/severity/system-error/exception/log fields.
- Per-lane PHY/link state: lane error status, 8GT and 16GT lane equalization presets, 20GT/25GT ESM lane equalization presets, and margining control/status for lanes 0-15.
- Power and link management state: ASPM-related capabilities, L1 PM substates, common-clock and clock-power-management controls, low-power thresholds, and link status/control fields.
- Bridge-window state for the beginning of `BIFPLR2_1`: primary/secondary/subordinate bus numbers, I/O base/limit, memory base/limit, prefetchable base/limit, and upper address halves.

Most fields are 16-bit or 32-bit masks with an `L` suffix. Some fields are single-bit booleans, while others are packed multi-bit values such as link speed, width, payload size, port number, error pointer, capability version, lane presets, timer values, and address-window fragments.

## Dependencies And Integration

This chunk has only preprocessor dependencies. It assumes normal C preprocessing and does not itself include or require a type definition.

Important integration dependencies are external:

- Companion NBIO register-offset headers must define the matching register addresses for these `BIFPLR1_1_*` and `BIFPLR2_1_*` mask/shift names.
- Driver code must apply the `SHIFT` and `MASK` pairs consistently when constructing register values or extracting fields. The header does not provide helper functions or range checks.
- Register access helpers in AMDGPU/DRM code determine access width, register aperture, ordering, locking, and whether a field is read-only, write-one-to-clear, write-one-to-set, or read/write.
- Hardware documentation or the generator input is required for reset values, legal enumerations, side effects, and reserved-bit handling.
- The capability-list `NEXT_PTR` fields imply interaction with adjacent capability definitions outside this chunk; this slice does not prove the complete capability chain.

## Risks

- The chunk begins mid-register: earlier `BIFPLR1_1_DEVICE_CNTL` field shifts before `MAX_PAYLOAD_SIZE` are outside this chunk, while the visible mask list includes fields such as `CORR_ERR_EN`, `NON_FATAL_ERR_EN`, `FATAL_ERR_EN`, `USR_REPORT_EN`, and `RELAXED_ORD_EN`.
- The chunk ends mid-register: only `BIFPLR2_1_ROM_BASE_ADDR__BASE_ADDR__SHIFT` is visible, so its mask and any remaining ROM-base fields are outside this chunk.
- These generated constants must remain mathematically consistent. A wrong mask, shift, or field name can compile cleanly but corrupt hardware programming.
- Many status registers include error or interrupt bits. Calling code must know whether writes clear status bits, set enables, or are ignored; the macro names alone do not encode write semantics.
- Reserved fields are exposed as masks in several groups. External code should not write reserved masks unless the hardware spec explicitly requires it.
- Per-lane repeated groups for lanes 0-15 are highly repetitive. Generator or copy/paste drift could affect only one lane and be hard to notice without cross-lane validation.
- Multi-bit controls such as payload size, read request size, timeout values, lane presets, ESM rates, margining payloads, and memory-window fragments require semantic validation by callers. This header only masks bit positions.
- `BIFPLR1_1` and `BIFPLR2_1` names are similar but refer to different bridge/root-port address blocks. Mixing masks across blocks in caller code would be a compile-time success if macro names exist but a hardware-programming error.

## Unresolved Cross-Chunk References

- Lines before 111826 contain the beginning of `BIFPLR1_1_DEVICE_CNTL`, including the register comment and earlier shift definitions for error enables and ordering controls.
- Lines after 114249 contain the rest of `BIFPLR2_1_ROM_BASE_ADDR` and likely the continuation of the `nbio_pcie0_bifplr2_cfgdecp` address block.
- Register address definitions for all visible fields are outside this chunk, likely in a companion offset header for NBIO 7.2.0.
- Include guards, generation metadata, and file-level comments are outside the requested range.
- Runtime users that program PCIe capabilities, AER/DPC handling, lane equalization, ESM calibration, margining, CCIX transport mode, and bridge windows are outside this header slice.
- Adjacent chunks are needed to verify that repeated per-lane groups, repeated bridge configuration blocks, and capability-chain `NEXT_PTR` values are consistent across the full generated file.
