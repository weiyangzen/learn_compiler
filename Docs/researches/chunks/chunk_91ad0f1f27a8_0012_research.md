# Chunk Research: chunk_91ad0f1f27a8_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 27422-29902

## Scope

This chunk is a generated NBIO 7.9.0 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, or executable statements.

The range starts mid-register at `PCIE0PortBExtCorr_ACTION_CONTROL`, after that register's comment and `APML_ERR_En__SHIFT` definition in the previous chunk. It then covers PCIe/NBIF RAS action controls, sync flood/NMI/poison/APML status and control fields, device-indirect steering and RC bridge indirect access fields, IOMMU L2A/L2B/cache/page-walk/perf fields, IOAPIC feature bits, and a large root-complex PCI/PCIe configuration-space field map through per-lane PCIe equalization controls for lanes 0-15. The next chunk begins with ACS enhanced capability fields after line 29902.

## APIs And Data Defined

- The public API surface is 2,143 `#define` lines naming bit shifts and masks.
- Macro names follow the generated `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` convention used by AMDGPU register helpers such as `REG_GET_FIELD` and `REG_SET_FIELD`.
- This file supplies bit positions and masks only. The matching register offsets and base indexes come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`.
- The first visible block is a partial continuation of `PCIE0PortBExtCorr_ACTION_CONTROL`, with `IntrGenSel`, `LinkDis_En`, and `SyncFlood_En` shifts/masks visible but `APML_ERR_En__SHIFT` outside this chunk.
- Repeated PCIe port action-control blocks cover `PCIE0PortBParityErr`, ports C-G `Serr`, `IntFatal`, `IntNonFatal`, `IntCorr`, `ExtFatal`, `ExtNonFatal`, `ExtCorr`, `ParityErr`, and NBIF1 port A equivalents. They all expose the same four action fields: APML error enable, interrupt generation select, link-disable enable, and sync-flood enable.
- RAS/system event blocks include `SYNCFLOOD_STATUS`, `NMI_STATUS`, `POISON_ACTION_CONTROL`, internal and egress poison status/mask/severity registers, `APML_STATUS`, `APML_CONTROL`, and `APML_TRIGGER`.
- Device-indirect and RC bridge indirect blocks include `NB_PCIE0DEVINDCFG[0-6]_STEERING_CNTL`, `NB_NBIF1DEVINDCFG0_STEERING_CNTL`, `NB_INTSBDEVINDCFG0_STEERING_CNTL`, `NB_PCIE0RCBDG_INDCFG[0-6]_RC_SMN_INDEX_EXTENSION/INDEX/DATA`, and `NB_NBIF1RCBDG_INDCFG0_RC_SMN_*`.
- IOMMU L2 blocks include L2 performance counters, L2A and L2B cache controls, DTC/ITC/PTC/PDC controls, page-size controls, clock/power gating, translation-walker controls, command-processor controls, credit controls, error rule controls, PPR interrupt coalescing, parity error enables, and ECO registers.
- The root-complex config-space block begins at `BIF_CFG_DEV0_RC_VENDOR_ID` and maps standard PCI header, bridge, PM capability, PCIe capability, MSI, SSID, vendor-specific, VC, device serial number, advanced error reporting, secondary enhanced capability, link control 3, lane error status, and lane equalization fields.
- PCIe lane equalization blocks repeat for lanes 0-15 with downstream/upstream 8.0 GT/s TX preset and RX preset hint fields.

## Control Flow

There is no runtime control flow in this chunk. The generated constants are consumed at compile time or in inline macro expansion by code that reads, writes, or updates hardware registers.

The typical consuming flow is:

1. NBIO 7.9 driver code includes `nbio_7_9_0_offset.h` and `nbio_7_9_0_sh_mask.h`.
2. A register access helper uses the offset macro, for example `regSYNCFLOOD_STATUS` or `cfgBIF_CFG_DEV0_RC_PCIE_LINK_CNTL3`, to reach the hardware register.
3. Field helpers paste the register and field names into this header's `__SHIFT` and `_MASK` macros.
4. The helper extracts or inserts the bitfield before issuing an MMIO/config-space read or write.

As a result, this chunk influences control flow indirectly. Incorrect masks or shifts can make later driver branches observe wrong status bits, program wrong RAS actions, corrupt IOMMU cache controls, or misconfigure PCIe root-complex capability fields even though this header itself has no branches.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Constants in the action-control blocks describe policy bits for APML error signaling, interrupt generation, link disable, and sync flood behavior for PCIe and NBIF error sources.
- Constants in status blocks describe hardware state reported by sync flood, NMI, poison, egress poison, APML, IOMMU L2, PCI status, PCIe link status, slot status, root error status, AER status, and lane error registers.
- Constants in mask/control blocks describe writable fields that can enable, disable, mask, or tune behavior in RAS poison handling, APML routing, devind steering, RC bridge indirect accesses, L2 cache/page-walk/credit behavior, IOAPIC features, PCI command/bridge control, PCIe device/link/slot/root controls, MSI, VC resources, AER masks/severity, and link equalization.
- Full-width masks such as `0xFFFFFFFFL` represent fields where the whole register value is meaningful. Narrow masks such as `0x000FL`, `0x0070L`, or `0xF8000000L` require callers to combine mask and shift correctly.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h` is the key companion header. It provides addresses such as `regSYNCFLOOD_STATUS 0xe88200`, `regAPML_CONTROL 0xe88371`, `regL2_PERF_CNTL_0 0x1580000`, `regFEATURES_ENABLE 0x1080000`, `cfgBIF_CFG_DEV0_RC_VENDOR_ID 0x0000`, `cfgBIF_CFG_DEV0_RC_PCIE_LINK_CNTL3 0x0274`, and `cfgBIF_CFG_DEV0_RC_PCIE_LANE_15_EQUALIZATION_CNTL 0x029a`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` includes both the offset and sh/mask headers for the NBIO 7.9 implementation.
- `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c` also includes both headers while registering NBIO RAS interrupt sources. In the visible source, the exact macros from this chunk are not directly referenced by name, but the header remains part of the compiled NBIO 7.9 register namespace.
- Register access depends on AMDGPU helper macros such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_EXT`, `WREG32_SOC15_OFFSET`, `REG_GET_FIELD`, and `REG_SET_FIELD`.
- IRQ source IDs used by the RAS manager come from `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/nbio/irqsrcs_nbif_7_4.h`, not from this header.

## Risks And Invariants

- The main invariant is exact bitfield-map fidelity. A one-bit shift error or mask typo can silently make all consumers read or write the wrong hardware field.
- The chunk begins mid-definition for `PCIE0PortBExtCorr_ACTION_CONTROL`. Any chunk-local completeness check must account for the missing comment and `APML_ERR_En__SHIFT` in the previous range.
- The chunk ends exactly after `BIF_CFG_DEV0_RC_PCIE_LANE_15_EQUALIZATION_CNTL`; the ACS enhanced capability fields are in the following range.
- Repeated action-control blocks intentionally share the same field layout. Automated deduplication or manual cleanup must not collapse names across ports or error classes because callers may depend on each concrete register symbol.
- Repeated PCIe lane equalization blocks intentionally share the same masks and shifts across lane numbers. Copy/paste mistakes in lane numbers would compile but target the wrong config-space field name.
- Some fields use 16-bit PCI config masks while others use 32-bit register masks. Consumers must preserve the generated literal widths and suffixes rather than normalizing all masks to one size.
- Several fields are named `Reserved` or include hardware-specific spellings such as `PTCAStoreFinalATSeperate`; generated names are part of the macro ABI and should not be corrected manually.
- This range is not a standalone header: the include guard is opened earlier and closed later, and many neighboring register groups are outside the requested slice.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `PCIE0PortBExtCorr_ACTION_CONTROL`, including its section comment and `APML_ERR_En__SHIFT`, is before line 27422.
- Previous chunk: ports before `PCIE0PortBExtCorr_ACTION_CONTROL`, including the start of the PCIE0 port B action-control sequence, are outside this report.
- Next chunk: `BIF_CFG_DEV0_RC_PCIE_ACS_ENH_CAP_LIST`, ACS capability/control, data link feature capability, and later root-complex config fields begin after line 29902.
- The numeric register addresses for all fields in this chunk must be resolved through `nbio_7_9_0_offset.h`; this sh/mask chunk cannot identify absolute MMIO/config addresses alone.
- Runtime semantics for which fields are programmed on which ASIC paths are outside this generated header and must be resolved from NBIO, RAS, PCIe, IOMMU, and platform initialization code.
- The hardware register database or generator that produced this file is not present in the chunk, so the authoritative reason for reserved fields, gaps, repeated layouts, and per-block naming is external.
