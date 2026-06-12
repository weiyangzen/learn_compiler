# Chunk Research: chunk_e4a789e6007e_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 14819-17240

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header slice. It contains C preprocessor constants only; there are no functions, structs, variables, or executable statements. The visible API contract is the standard generated field naming scheme:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The range starts inside the `BIF_CFG_DEV1_EPF2_0` PCIe configuration-space extended capability block, at `PCIE_TLP_PREFIX_LOG1`, after the first TLP prefix log register was defined in the previous chunk. It then covers BAR enhancement, power budget, dynamic power allocation, ACS, and ARI fields for endpoint function `DEV1_EPF2_0`.

The chunk then enters two PCIe bridge/root-port address blocks:

- `nbio_pcie0_bifplr0_cfgdecp`: a complete `BIFPLR0_0` PCIe bridge/root-port configuration and extended-capability mask set through `PCIE_ESM_CAP_7`.
- `nbio_pcie0_bifplr1_cfgdecp`: the beginning of the next repeated bridge/root-port instance, `BIFPLR1_0`, through the first nine `SLOT_CAP` shifts.

## APIs And Register Groups

The exported API is a collection of compile-time bitfield constants consumed with companion register address definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`.

Visible `BIF_CFG_DEV1_EPF2_0` groups:

- `PCIE_TLP_PREFIX_LOG1` through `LOG3`: 32-bit TLP prefix log fields. `LOG0` is a cross-chunk predecessor.
- BAR enhanced capability list and BAR1-BAR6 capability/control fields: capability ID/version/next-pointer, supported BAR sizes, BAR index, total BAR count, and selected BAR size.
- Power budget enhanced capability fields: data selector, base power, scale, PM state/substate, type, rail, and system allocation.
- Dynamic Power Allocation fields: DPA capability, latency indicator, status, control, and substate power allocation registers 0-7.
- Access Control Services fields: ACS enhanced capability list, ACS capability bits, and ACS control enable bits for source validation, translation blocking, peer-to-peer redirect, upstream forwarding, egress control, and direct translated peer-to-peer behavior.
- Alternative Routing-ID Interpretation fields: ARI enhanced capability list, ARI capability bits, next function number, and ARI control function group fields.

Visible `BIFPLR0_0` groups:

- PCI conventional and bridge configuration fields: vendor/device IDs, command/status, revision/class/prog-interface, cache line, latency, header/BIST, primary/secondary/subordinate bus numbers, I/O windows, memory windows, prefetchable memory windows, capability pointer, interrupt line/pin, bridge control, and extended bridge control.
- Power management and PCIe capability fields: PMI capability list/capability/status-control, PCIe capability list, device capability/control/status, link capability/control/status, slot capability/control/status, root control/capability/status, and PCIe capability version 2 registers.
- MSI and identity fields: MSI capability list/control/address/data, SSID capability, MSI map capability and map address registers.
- Vendor-specific and Virtual Channel fields: VSEC list/header/scratch registers, VC capability, port VC control/status, and VC0/VC1 resource capability/control/status fields.
- Device serial number and Advanced Error Reporting fields: device serial number low/high words, AER enhanced capability, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status, error source ID, and TLP prefix logs.
- PCIe secondary extended capability fields: link control 3, lane error status, lane 0-15 equalization controls, ACS, multicast, L1 PM substates, Downstream Port Containment, and Root Port PIO status/mask/severity/system-error/exception/logging fields.
- ESM fields: ESM enhanced capability list, headers, status/control, and `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`, which enumerate supported Equalization/Symbol-rate Mode bits from low speed entries through `ESM_28P0G`.

Visible `BIFPLR1_0` groups:

- The beginning of a repeated bridge/root-port instance with the same conventional PCI and PCIe capability structure as `BIFPLR0_0`.
- Complete visible groups include vendor/device IDs, command/status, class/revision/header/BIST, bus numbering, I/O and memory windows, interrupt/bridge controls, PMI capability/status, PCIe capability, device capability/control/status, link capability/control/status.
- The chunk ends inside `BIFPLR1_0_SLOT_CAP` after shifts through `SLOT_PWR_LIMIT_SCALE`; the remaining `SLOT_CAP` shifts and all corresponding masks are in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor exposes constants, and all behavior happens in downstream C code that includes this header.

The practical use flow is:

1. NBIO/amdgpu code includes `nbio/nbio_7_0_sh_mask.h`.
2. Code chooses a register address from `nbio_7_0_offset.h`, using names such as `cfgBIF_CFG_DEV1_EPF2_0_PCIE_BAR_ENH_CAP_LIST`, `cfgBIFPLR0_0_LINK_STATUS`, or `cfgBIFPLR1_0_LINK_STATUS`.
3. Register helper macros or explicit bit operations combine the visible `*_MASK` and `*_SHIFT` values to compose writes or decode reads.
4. Hardware state changes through PCI config/MMIO access outside this file.

Direct include sites visible in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.

## State And Semantics

This chunk defines immutable compile-time constants. It does not allocate storage, retain runtime state, or perform synchronization.

The modeled state is hardware register state:

- PCIe endpoint capability state for `BIF_CFG_DEV1_EPF2_0`: BAR sizing/selection, power budget reporting, dynamic power allocation substates, ACS policy, ARI capability, and error-log TLP prefix values.
- PCI bridge/root-port configuration state for `BIFPLR0_0` and the visible prefix of `BIFPLR1_0`: command enables, bridge decode windows, bus numbering, reset/bridge control, interrupt configuration, status/error flags, and capability-chain pointers.
- PCIe link and device state: payload/read-request sizes, relaxed ordering, extended tags, no-snoop, link speed/width, ASPM/PM controls, retraining, link bandwidth interrupts/status, and slot/root PME controls.
- Error handling and logging state: conventional PCI status bits, AER uncorrectable/correctable status/mask/severity, root error command/status, source IDs, header logs, TLP prefix logs, DPC status/control, and RP PIO status/masks/logs.
- Power-management state: PMI power state, PME enables/status, auxiliary power, L1 PM substate capability/control, DPA substates, power budget fields, and link clock power management controls.
- Routing/isolation state: ACS, ARI, multicast, virtual channel mappings, port arbitration controls, MSI/MSI-map address fields, and secondary bus/window decode controls.
- High-speed link training/ESM state: per-lane equalization controls and ESM capability bitmaps for many enumerated speeds.

Repeated groups are central to the semantics. `BIFPLR1_0` mirrors the visible `BIFPLR0_0` conventional and PCIe capability layout, and lane-equalization registers repeat for lanes 0-15. Consumer code must use the instance-specific macro names rather than assuming one root-port instance applies to another.

## Dependencies

This header depends only on the C preprocessor and its surrounding include guard, but its constants are useful only with other generated and driver-side components:

- `nbio_7_0_offset.h` supplies the matching `cfg*` register addresses for the `BIF_CFG_DEV1_EPF2_0`, `BIFPLR0_0`, and `BIFPLR1_0` names in this chunk.
- AMDGPU/NBIO register access helpers supply the read/write path that applies these masks and shifts to PCI config or MMIO values.
- `amdgpu/nbio_v7_0.c` and `amdgpu/soc15.c` include this header for NBIO 7.0 hardware programming paths.
- Power-management code under `pm/powerplay/hwmgr/smu10_inc.h` includes the same mask definitions when building SMU10/NBIO-related register tables.
- Correctness depends on generated ASIC register data matching the NBIO 7.0 hardware specification; the header itself has no validation logic.

## Risks And Edge Cases

- The chunk starts at `BIF_CFG_DEV1_EPF2_0_PCIE_TLP_PREFIX_LOG1`; `LOG0` and the preceding AER capability/header-log context are in the previous chunk. A merged per-file report should connect the four TLP prefix log registers and the preceding AER group.
- The chunk ends inside `BIFPLR1_0_SLOT_CAP`, before `ELECTROMECH_INTERLOCK_PRESENT`, `NO_COMMAND_COMPLETED_SUPPORTED`, `PHYSICAL_SLOT_NUM`, and all `SLOT_CAP` masks for `BIFPLR1_0`. This register contract is incomplete in this chunk alone.
- Several fields are full-width or high-bit masks, such as `0xFFFFFFFFL`, `0xFF000000L`, and `0x80000000L`. Consumers should treat register values as unsigned-width hardware values to avoid signedness surprises.
- The generated names include fields whose semantic polarity is easy to misuse, including mask registers named `*_MASK`, status fields named `*_STATUS`, severity fields, and write/control enables. The double use of the word `MASK` in names such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK` is intentional generated naming.
- Registers in the PCI and PCIe capability space often contain mixed read-only status, writable control, and write-one-clear status bits. A broad read-modify-write using the wrong mask can accidentally clear error state or change link/power behavior.
- Bridge decode window fields split addresses across low/upper registers, especially I/O, memory, and prefetchable memory windows. Consumers must compose them with the companion offset/register width expectations, not from this chunk alone.
- Repeated bridge/root-port instances have almost identical fields. Copying a `BIFPLR0_0` macro into code intended for `BIFPLR1_0`, or using an endpoint `BIF_CFG_DEV1_EPF2_0` macro with a bridge-port address, would compile but target the wrong hardware field.
- ESM capability registers are dense bitmaps with many similarly named speed fields. Off-by-one errors in generated or consuming code would be hard to see in review because neighboring masks differ only by bit position or decimal speed suffix.
- Some capability list fields expose only `CAP_ID`, `CAP_VER`, and `NEXT_PTR`. The chunk does not define valid capability IDs, values, or sequencing rules; downstream code must rely on PCIe specifications or hardware programming guides.

## Unresolved Cross-Chunk References

- Previous chunk: completes the earlier `BIF_CFG_DEV1_EPF2_0` AER section, including `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_HDR_LOG0-3`, and `PCIE_TLP_PREFIX_LOG0`.
- Next chunk: completes `BIFPLR1_0_SLOT_CAP`, then likely continues `BIFPLR1_0` slot/root/device-capability-v2/MSI/vendor/VC/AER/secondary/DPC/ESM fields analogous to `BIFPLR0_0`.
- Address values are not in this chunk. They come from `nbio_7_0_offset.h`, which contains `cfgBIF_CFG_DEV1_EPF2_0_*`, `cfgBIFPLR0_0_*`, and `cfgBIFPLR1_0_*` register-address definitions.
- Register helper macros and call sites that interpret these constants are outside the requested range, mainly in AMDGPU/NBIO and SOC15 code.
- Hardware value enumerations, reset values, access types, and side effects are not encoded here. This chunk only provides bit positions and masks.
