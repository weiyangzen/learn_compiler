# Chunk Research: chunk_6cb91383d924_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 54254-56634

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header segment. It contains 2,179 preprocessor definitions: 1,096 `...__SHIFT` constants and 1,083 `..._MASK` constants. There are no functions, structs, enums, includes, executable statements, storage definitions, or compile-time conditionals visible in this range.

The range starts in the middle of `BIFPLR0_1_PCIE_L1_PM_SUB_CNTL2`, continues through the remaining `BIFPLR0_1` PCIe DPC, Root Port PIO, and ESM capability field definitions, then introduces `addressBlock: nbio_pcie0_bifplr1_cfgdecp`. The remainder covers a large `BIFPLR1_1` PCI/PCIe root-port configuration-space field namespace from standard PCI config header fields through DPC, Root Port PIO, and ESM capability fields. The chunk ends in the middle of `BIFPLR1_1_PCIE_ESM_CAP_6`.

## API Surface

The exported API is a flat C preprocessor namespace. Each register field is represented as one or both of:

- `REGISTER__FIELD__SHIFT`: the bit offset for the field.
- `REGISTER__FIELD_MASK`: the mask for the field in the containing register.

No register addresses are defined here. Consumers must pair these field macros with address/offset macros from companion NBIO register headers and with AMDGPU register read/write helpers elsewhere.

Major visible macro groups:

- `BIFPLR0_1_PCIE_L1_PM_SUB_CNTL2`: the visible tail of the L1 PM substate control-2 field layout, covering `T_POWER_ON_VALUE` shift and the scale/value masks.
- `BIFPLR0_1_PCIE_DPC_*`: Downstream Port Containment enhanced capability header, capability, control, status, and error-source fields. These expose trigger enable/status/reason, interrupt enable/status, software trigger, poisoned TLP egress blocking, DL active error correction, root-port busy state, PIO log size, and first-error pointer fields.
- `BIFPLR0_1_PCIE_RP_PIO_*`: root-port PIO error status, mask, severity, system error, exception, header logs, implementation-specific log, and prefix logs. The repeated error fields cover config, I/O, and memory unsupported-request, completer-abort, and completion-timeout categories.
- `BIFPLR0_1_PCIE_ESM_*`: ESM capability list/header/status/control fields plus `ESM_CAP_1` through `ESM_CAP_7`. These enumerate supported equalization or data-rate steps from `8P0G` through `28P0G` in tenth-step increments, with one bit per supported rate point.
- `BIFPLR1_1_*` standard PCI/PCI-to-PCI bridge config fields: vendor/device ID, command/status, revision/class codes, cache/latency/header/BIST, bus numbering, I/O and memory base/limit windows, prefetchable windows, capability pointer, interrupt line/pin, and bridge/extended bridge controls.
- `BIFPLR1_1_PMI_*`: power-management capability and status/control fields, including PME support/status, D-state selection, NoSoftRst, and data-scale/data-select fields.
- `BIFPLR1_1_PCIE_*` base PCIe capability fields: PCIe capability header, device/link/slot/root capability, control, and status registers, including payload size, read request size, relaxed ordering, error reporting enables, link speed/width, ASPM, RCB, retrain/disable, slot power/indicator/control, PME interrupt, CRS visibility, and related status bits.
- `BIFPLR1_1_DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`: PCIe capability 2 and link 2 fields for completion timeout, LTR, OBFF, atomic ops, TPH, EETLP prefix support, target link speed, compliance/de-emphasis, equalization controls, selected de-emphasis, and equalization phase status.
- `BIFPLR1_1_MSI_*`, `SSID_*`, and `MSI_MAP_*`: MSI capability list/control/address/data fields, subsystem vendor/device IDs, and MSI mapping capability/address fields.
- `BIFPLR1_1_PCIE_VENDOR_SPECIFIC*` and `PCIE_VC*`: vendor-specific extended capability fields and virtual-channel capability/control/status/resource fields for VC0 and VC1.
- `BIFPLR1_1_PCIE_DEV_SERIAL_NUM_*`: device serial-number extended capability header and two 32-bit serial-number words.
- `BIFPLR1_1_PCIE_ADV_ERR_RPT_*` and AER fields: uncorrectable/correctable error status, masks, severity, advanced error capability/control, header logs, root error command/status, error source IDs, and TLP prefix logs.
- `BIFPLR1_1_PCIE_SECONDARY_*`: secondary PCIe extended capability fields, link control 3, lane error status, and per-lane equalization controls for lanes 0 through 15.
- `BIFPLR1_1_PCIE_ACS_*`: Access Control Services capability and control bits such as source validation, translation blocking, P2P request/completion redirect, upstream forwarding, egress control, direct translated P2P, and egress-vector size.
- `BIFPLR1_1_PCIE_MC_*`: multicast capability/control, address, receive, block-all, block-untranslated, and overlay BAR fields.
- `BIFPLR1_1_PCIE_L1_PM_SUB_*`: L1 PM substate capability list, capability, control, and control-2 fields for L1.1/L1.2 support/enables, common-mode restore time, LTR threshold, and power-on timing.
- `BIFPLR1_1_PCIE_DPC_*`, `BIFPLR1_1_PCIE_RP_PIO_*`, and `BIFPLR1_1_PCIE_ESM_*`: `BIFPLR1_1` mirrors the DPC, Root Port PIO, and ESM field families described for `BIFPLR0_1`. In this chunk, `BIFPLR1_1_PCIE_ESM_CAP_6` is only partially visible.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows generated hardware register order:

1. Complete the visible tail of `BIFPLR0_1` L1 PM substate control-2 fields.
2. Emit `BIFPLR0_1` DPC, Root Port PIO, and ESM capability fields.
3. Start the `nbio_pcie0_bifplr1_cfgdecp` address block at line 54870.
4. Emit `BIFPLR1_1` standard PCI bridge config-space fields.
5. Emit `BIFPLR1_1` PCI PM, PCIe base capability, MSI, SSID, MSI map, vendor-specific, virtual-channel, device serial number, AER, secondary PCIe, ACS, multicast, L1 PM substate, DPC, Root Port PIO, and ESM field groups.
6. Stop partway through `BIFPLR1_1_PCIE_ESM_CAP_6`.

Runtime behavior is supplied by code outside this header. Typical consumers read a 16-bit or 32-bit register value, mask with `..._MASK`, shift by `...__SHIFT`, and interpret or update the field according to hardware rules.

## State Model

This chunk does not own software state. It models hardware register state by naming bit positions and masks for PCI, PCIe, NBIO port-layer, error-reporting, power-management, containment, and equalization-related fields.

Important state categories represented here:

- PCI bridge configuration state: command enables, status/error bits, bus numbering, resource windows, interrupt routing, and bridge controls.
- PCIe link/device state: maximum/current payload/read-request sizes, link speed/width, training state, ASPM, common clock, retrain/disable controls, slot/root status, completion timeout, LTR, OBFF, equalization, de-emphasis, and link autonomous bandwidth bits.
- Error state and error policy: AER uncorrectable/correctable status bits, masks, severity controls, root error commands/status, DPC trigger state, Root Port PIO exception classes, and PIO header/prefix logs.
- Interrupt and capability state: MSI control/address/data, PM capability/status/control, SSID fields, MSI mapping fields, device serial number words, vendor-specific headers, and PCIe extended capability list links.
- Isolation and traffic policy state: virtual-channel arbitration/resource controls, ACS capability/control bits, multicast controls, and PIO request class handling.
- Power-management state: L1 PM substate support/enables, common-mode restore time, LTR L1.2 threshold, and T_POWER_ON scale/value fields.
- ESM rate bitmap state: `ESM_CAP_*` fields expose one-bit support flags for named rate points such as `8P0G`, `16P5G`, `23P5G`, and similar values.

Several field families intentionally repeat across `BIFPLR0_1` and `BIFPLR1_1`. These are separate hardware/register namespaces, not duplicate software definitions.

## Dependencies

- The rest of `nbio_7_0_sh_mask.h` provides the include guard, earlier field definitions, and later field definitions outside this range.
- Companion generated NBIO 7.0 headers are required for register addresses and offsets. This chunk only describes bit positions and masks.
- AMDGPU NBIO/PCIe code, PCI config accessors, DPC/AER handlers, power-management code, and link-training/equalization code are likely runtime users, but no call sites are visible in this header segment.
- Semantic interpretation depends on PCI/PCIe specifications and AMD NBIO 7.0 register documentation. The macros do not encode access width, read/write permissions, write-one-to-clear behavior, reset domain, firmware ownership, valid programming sequence, or reserved-bit handling.
- Numeric masks use `L`-suffixed C integer literals. Callers should use types wide enough for the 32-bit masks such as `0xFFFFFFFFL`, `0xE0000000L`, and `0xFFF00000L`.

## Risks

- This is generated hardware ABI data. Manual edits can silently break register extraction or update logic while still compiling cleanly.
- The chunk starts and ends mid-register-family. A consumer or generated-report merger must not treat this line range as a complete definition of `BIFPLR0_1_PCIE_L1_PM_SUB_CNTL2` or `BIFPLR1_1_PCIE_ESM_CAP_6`.
- Many macros differ only by instance prefix (`BIFPLR0_1` vs `BIFPLR1_1`), lane number, VC number, or capability block. Copying a mask from the wrong instance or field family would compile but target the wrong register layout.
- Status/error fields may be hardware-updated or write-one-to-clear in real registers. This header does not distinguish read-only status, write-clear status, sticky error bits, or side-effecting control bits.
- Read-modify-write users must preserve reserved and unrelated fields. Masks here identify visible fields but do not say which reserved bits are safe to write as zero.
- PCIe capability-list and extended-capability headers include `CAP_ID`, `CAP_VER`, `NEXT_PTR`, and related fields. Mismatch between these masks and address/default headers can corrupt software enumeration of PCIe capabilities.
- DPC, AER, Root Port PIO, ACS, multicast, L1 PM substate, and ESM fields are operationally sensitive. Incorrect programming can affect error containment, interrupt routing, peer-to-peer isolation, link power state entry/exit, link equalization behavior, or logged error diagnosis.

## Unresolved Cross-Chunk References

- Previous chunk: required for the start of `BIFPLR0_1_PCIE_L1_PM_SUB_CNTL2`, including at least the preceding control-2 shift definitions and surrounding L1 PM substate context.
- Next chunk: required for the remainder of `BIFPLR1_1_PCIE_ESM_CAP_6` masks after `ESM_23P5G_MASK` and the following `BIFPLR1_1_PCIE_ESM_CAP_7` fields.
- Earlier `BIFPLR0_1` context: this chunk only contains the tail of the `BIFPLR0_1` port-layer capability set. Standard PCI/PCIe, MSI, AER, secondary PCIe, ACS, multicast, and L1 PM substate fields for that instance are outside this range.
- File-level context: the include guard and any file comments/license are outside this chunk.
- Register-address and default-value headers: needed to associate these masks/shifts with physical register offsets and reset/default values.
- Runtime users: not visible here. Inspecting AMDGPU NBIO, PCIe, AER/DPC, power-management, and link-training code is needed to determine which fields are read for diagnostics, programmed during initialization, or left as hardware documentation only.
