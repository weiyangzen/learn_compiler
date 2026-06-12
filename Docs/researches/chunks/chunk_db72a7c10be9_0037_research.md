# Chunk Research: chunk_db72a7c10be9_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 88107-90522

## Scope And Role

This chunk is a generated AMDGPU NBIO 7.0 register field shift/mask header section. It defines C preprocessor constants only; there are no functions, structs, enums, branches, or executable side effects.

The visible API consists of `_SHIFT` and `_MASK` macros for fields in NBIO IOMMU L2 instance 2, a PCIe dummy configuration block, PCIe root/bridge function `BIFPLR0_2`, and the beginning of parallel PCIe function `BIFPLR1_2`. These macros are intended to be paired with companion address/offset definitions and AMDGPU register read/modify/write helpers.

The chunk starts in the tail of `IOMMU_L2_2_IOMMU_STATUS` masks, covers the remaining visible IOMMU capability/MMIO/SMMU identification definitions, then covers the full `nbio_iohub_nb_pciedummy0_pciedummy_cfgdec` block visible here, a large `nbio_pcie0_bifplr0_cfgdecp` block through PCIe ESM capabilities, and ends in the middle of `BIFPLR1_2_IO_BASE_LIMIT_HI`.

## APIs And Visible Entry Points

The macro API follows the generated convention:

- `REGISTER__FIELD__SHIFT`: bit position for a hardware field.
- `REGISTER__FIELD_MASK`: mask for isolating or clearing that field.
- Comment markers such as `//BIFPLR0_2_DEVICE_CAP` group the macros for one register.
- `// addressBlock:` comments mark generated hardware address block boundaries.

Major visible macro namespaces:

- `IOMMU_L2_2_*`: IOMMU PCI config-style identity, command/status, capability, MSI, MMIO control, range, dummy, L2/IOHC stall, and SMMU identification fields.
- `NB_PCIEDUMMY0_2_*`: compact dummy PCIe endpoint/config decode fields for vendor/device ID, command/status, class/revision, and header type.
- `BIFPLR0_2_*`: PCIe bridge/root port configuration and enhanced capability fields, including standard PCI command/status/header, bridge windows, PM, PCIe capability, MSI/MSI mapping, vendor-specific capability, virtual channels, device serial number, AER, secondary PCIe, ACS, multicast, L1 PM substates, DPC/RP PIO, and ESM link-speed capability registers.
- `BIFPLR1_2_*`: the start of a second BIFPLR PCIe configuration block. The visible subset mirrors the early bridge/header/window portion of `BIFPLR0_2`.

## Control Flow

There is no runtime control flow. The chunk is declarative metadata consumed by code elsewhere.

The structural flow is sequential:

1. Finish the last visible `IOMMU_L2_2_IOMMU_STATUS` masks and define IOMMU revision, class, BIST, subsystem ID, capability pointer, interrupt, capability-header/base/range/misc, MSI, MSI mapping, writable override, MMIO control, range, dummy, stall-control, and SMMU ID fields.
2. Switch to `nbio_iohub_nb_pciedummy0_pciedummy_cfgdec` and define minimal dummy PCIe config-space fields.
3. Switch to `nbio_pcie0_bifplr0_cfgdecp` and define conventional PCI/PCIe bridge config-space fields: IDs, command/status, class/header/BIST, bus numbers, I/O and memory apertures, bridge controls, PM capability, PCIe capability, link/device/slot/root fields, and PCIe capability version 2 fields.
4. Continue `BIFPLR0_2` through MSI, SSID, MSI-map, vendor-specific, virtual-channel, device-serial, AER, secondary PCIe, lane equalization, ACS, multicast, L1 PM substate, DPC, RP PIO, and ESM capability masks.
5. Begin `nbio_pcie0_bifplr1_cfgdecp` with the same early PCIe bridge-style definitions as `BIFPLR0_2`, ending before the masks for `BIFPLR1_2_IO_BASE_LIMIT_HI`.

Downstream code is expected to compose register values by clearing `_MASK`, shifting field values by `_SHIFT`, and writing through NBIO/PCIe register access paths. Status fields are expected to be decoded by masking and shifting readback values.

## State And Data

All state represented here is hardware register state encoded as bitfields.

Key state categories:

- IOMMU identity and PCI config state: revision, programming interface, subclass/base class, cache line, latency, header/BIST, subsystem IDs, capability pointers, and interrupt line/pin.
- IOMMU capability state: capability header type/revision/extension flags, base address low/high, valid unit/bus/device range, MSI vectors for normal/PPR/GA signaling, address/data fields, architecture mode, SMMU MMIO enable/lock, DVM mode, and MSI mapping enable/fixed/type fields.
- IOMMU MMIO/SMMU state: writable control bits for prefetch/PPR/NX/GT/IA/GA/HE/PC, ATS/GATS/GLX/GAM/dual-PPR/dual-event-log support, range fields, DSFX/DSCX/DSSX dummy fields, poison/DVM and IOHC stall controls, and SMMU IDR/IIDR/AIDR capabilities such as S1/S2 support, TTF, ATS, PRI, VMID/ASID width, queue sizes, output address size, granule support, stall limits, implementer, variant, product, and architecture revision.
- PCI bridge state for `BIFPLR0_2` and the visible `BIFPLR1_2` subset: command bits, status/error flags, revision/class/header, bus numbering, I/O/memory/prefetchable windows, interrupt line/pin, parity/SERR/VGA/ISA/secondary reset controls, and power-management capability/status.
- PCIe capability state: device capabilities/control/status, link capabilities/control/status, slot capabilities/control/status, root control/status, PCIe capability 2 link/device controls, MSI message control/address/data, subsystem ID, MSI-map base address, vendor-specific scratch fields, and virtual-channel arbitration/resource state.
- Reliability and error state: AER uncorrectable/correctable status/mask/severity fields, advanced error capability control, header/TLP prefix logs, root error command/status/source ID, DPC capabilities/control/status/source ID, and root-port PIO status/mask/severity/system-error/exception/log fields.
- Isolation and routing state: ACS capability/control bits for source validation, translation blocking, peer-to-peer redirects, upstream forwarding, egress control, and direct translated P2P; multicast group, address, receive, block, untranslated-block, and overlay BAR fields.
- Link training and power state: lane equalization fields for lanes 0-15, secondary link control/status, L1 PM substate capability/control/timing fields, supported link speeds, compliance/de-emphasis controls, and ESM capability bitmaps.
- ESM capability state: `BIFPLR0_2_PCIE_ESM_CAP_1` through `_7` expose dense per-speed support bits from roughly `ESM_8P0G` through `ESM_28P0G`, with one bit per 0.1G step in the visible ranges.

Most constants use an `L` suffix and are sized to 8-, 16-, or 32-bit register fields depending on the target register. Reserved fields are explicitly named and masked in several registers.

## Dependencies

This chunk depends on the generated AMDGPU ASIC register header ecosystem:

- Companion NBIO 7.0 address/offset headers provide the actual register addresses. This file only supplies field positions and masks.
- Earlier and later sections of `nbio_7_0_sh_mask.h` provide adjacent fields for registers split by the chunk boundaries and additional repeated PCIe/IOMMU instances.
- Driver code must use the exact generated macro spelling, including mixed-case names such as `IOMMU_L2_2_L2_IOHC_DmaReq_Stall_Control` and `BIFPLR0_2_PCIE_DPC_CAP_LIST`.
- PCI/PCIe semantic interpretation comes from hardware specs and AMD register-generation metadata; this header does not encode access width, reset values, write-one-to-clear behavior, or sequencing requirements.
- Callers are expected to combine these masks with standard AMDGPU register helpers, PCI config access paths, and any companion `*_offset.h`/`*_d.h` definitions.

## Risks And Edge Cases

- The chunk starts mid-register: only four `IOMMU_L2_2_IOMMU_STATUS` masks are visible at lines 88107-88110. The corresponding comment, earlier shifts, and earlier masks are outside this chunk.
- The chunk ends mid-register: `BIFPLR1_2_IO_BASE_LIMIT_HI` includes only `IO_BASE_31_16__SHIFT` and `IO_LIMIT_31_16__SHIFT` at lines 90521-90522. Its masks are outside this chunk.
- Many PCIe error/status bits may have side-effect access semantics in hardware, such as write-one-to-clear or latched status, but this mask header does not state those semantics.
- Reserved fields have generated masks. Register update code should generally preserve reserved bits unless a hardware programming sequence explicitly requires a value.
- Repeated register layouts invite copy/paste mistakes. `BIFPLR0_2` and `BIFPLR1_2` early bridge fields are near mirrors, but macros are instance-specific and compile-time interchangeable only by name, not by register address.
- AER, DPC, RP PIO, ACS, multicast, L1 PM, and ESM fields can affect error containment, peer-to-peer routing, power state entry, and link behavior. Incorrect masks can compile successfully while causing platform-level PCIe behavior changes.
- Multi-register values are split across low/high or multiple log words, including MSI addresses, MSI map addresses, prefetchable memory windows, serial number, MC address/overlay fields, AER header logs, TLP prefix logs, and RP PIO logs. Callers must update/read all pieces consistently.
- ESM capability fields are dense one-bit speed maps. Off-by-one speed-to-bit mapping errors are easy because the field names increment by 0.1G while bit positions increment by one.
- The generated header does not expose validation that `_SHIFT` and `_MASK` agree. Any manual edit or stale generated data would silently affect all downstream users.

## Unresolved Cross-Chunk References

- The beginning of `IOMMU_L2_2_IOMMU_STATUS` is immediately before line 88107 and is required for a complete status register map.
- Earlier chunks are needed to understand the surrounding IOMMU L2 instance 2 address block and any preceding IOMMU status/control fields.
- Later chunks are needed for the rest of `BIFPLR1_2_IO_BASE_LIMIT_HI` and the remaining `BIFPLR1_2` PCIe capability, AER, DPC, RP PIO, and ESM definitions.
- Companion NBIO 7.0 register offset/address headers are required to map these field macros to register addresses.
- Driver source using these macros is outside this chunk, so write ordering, access width, polling loops, and side-effect handling remain unresolved.
