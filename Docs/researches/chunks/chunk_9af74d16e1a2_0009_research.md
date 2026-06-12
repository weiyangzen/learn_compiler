# Chunk Research: chunk_9af74d16e1a2_0009

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 19488-21941

## Scope

This chunk is a generated AMD NBIO 7.7.0 register offset header segment. It contains only preprocessor constants, not executable C code. The public API exposed by the chunk is the set of `reg...` register offset macros and matching `reg..._BASE_IDX` macros used by AMDGPU register access helpers such as `SOC15_REG_OFFSET(...)`, `RREG32_*`, and `WREG32_*`.

The requested range starts in the middle of `nbio_pcie1_bifp5_pciedir_p` and ends in the middle of `nbio_pcie0_bifplr0_cfgdecp`, so both boundaries depend on neighboring chunks for complete address-block coverage.

## Register Blocks And APIs

- Lines 19488-19659 continue `nbio_pcie1_bifp5_pciedir_p` at base address `0x11245000`. This tail exposes `regBIFP5_*` PCIe port macros for RX sequencing and credit allocation, error injection, NAK/LTR capture, private AER controls, link-control state and training controls, L1 PM substates, strap registers, save/restore registers, TX replay/credit/flow-control state, and TXCLK performance counters. All visible macros in this subrange use base index `5`.
- Lines 19662-19991 define the full `nbio_pcie1_pciedir` block at base address `0x11280000`. The `regBIF1_*` API covers a PCIe directory/port instance: scratch and counters, generic PCIe control, TX requester/skid/power controls, lane status, error control, RX controls and credits, AER private controls, LC training/speed/state/coefficients, strap and L1 PM substate registers, TX sequence/replay/credit/flow-control registers, master-control registers, and TXCLK performance counters. These constants also use base index `5`.
- Lines 19994-20003 expose two small IOHUB/NB config helpers: `regNB_NBCFG0_NBCFG_SCRATCH_4` from `nbio_iohub_nb_nbcfg_nb_cfgdec` at `0x13b00000`, and `regFASTREG_APERTURE` from `nbio_iohub_nb_fastreg_fastreg_cfgdec` at `0x13b07000`.
- Lines 20006-20515 define `nbio_iohub_nb_misc_misc_cfgdec` at base address `0x13b10000`. This is a broad NB miscellaneous register API including NB control/revision, bus and MMIO/DRAM window programming, bridge remap entries, software interrupt controls, CAM target/data registers, DMA dropped-log registers, PCIe VDM controls, stall controls, indirect/trap request/response registers, NBIF/PCIE link and power controls, clock/power-gating controls, reset and doorbell-related controls, trap comparators, ATOMIC and SMN routing controls, performance-counter controls, and MCA interrupt control.
- Lines 20518-20803 define `nbio_iohub_nb_rascfg_ras_cfgdec` at base address `0x13b20000`. The `regPARITY_*`, `regRAS_*`, and `*_ACTION_CONTROL` macros expose RAS configuration and error handling state: parity severity controls, global RAS status, uncorrected/corrected/UCP status and counters, scratch registers, per-event action routing for parity and PCIe/NBIF port errors, fatal/nonfatal/corrected interrupt counters, poison/PER sink controls, PCC controls, and APML trigger registers.
- Lines 20806-20813 include an empty block marker for `nbio_iohub_nb_intSBdevindcfg0_devind_cfgdecp` and a single `regFEATURES_ENABLE` macro under `nbio_iohub_nb_ioapiccfg_ioapic_cfgdec` at `0x14300000`.
- Lines 20816-20893 define `nbio_iohub_iommu_l2a_l2acfg` at base address `0x15700000`, with IOMMU L2A performance counter, counter high, counter select, clock-gating, debug, ATC VMID, bank-select, and ECO control macros.
- Lines 20896-20897 mark `nbio_iohub_iommu_l2ashdw_l2ashdw`, but no register macros appear in this range for that block.
- Lines 20900-21595 define multiple NBIF0/BIF/RCC/GDC decode regions mapped at `0xd0000000` or derived PF/VF windows. They expose indirect MM index/data registers, BIOS/SBIOS scratch space, interrupt controls, GFX MMIO CAM remapping, RCC strap registers, endpoint/downstream PCIe controls, DPA and PME controls, RCC configuration/IOV/peer/bus-number registers, BIF strap/status/flush/mailbox registers, GDC doorbell range and power controls, and GFX MSI-X vector/PBA registers.
- Lines 21598-21699 define `nbio_iohub_nb_nbcfg_nb_cfgdec` at high base address `0xfffe00000000`. The `regNB_NBCFG1_*` macros model NB PCI config-space fields, SMN index/data windows, scratch registers, DRAM slot window registers, index/data mutexes, performance counter control, and word aliases for vendor/device/revision fields.
- Lines 21702-21941 begin `nbio_pcie0_bifplr0_cfgdecp` at high base address `0xfffe00009000`. The visible `regBIFPLR0_2_*` macros cover PCI/PCIe root-port config fields: vendor/device IDs, command/status, class/header fields, bridge bus and memory windows, PM capability, PCIe capability, device/link/slot/root controls and statuses, MSI capability fields, SSID/MSI-map/vendor-specific/VC/device-serial/AER enhanced capabilities, secondary PCIe lane equalization and lane error status, ACS capability/control, and the first MC enhanced capability list macro.

## Control Flow

There is no runtime control flow in this chunk. Inclusion-time behavior is pure C preprocessor substitution: consumers include the header, reference a macro by symbolic name, and the compiler substitutes the numeric register offset and base-index constants.

Operational control flow exists in downstream AMDGPU code that combines these constants with register-access helpers. The chunk itself does not validate access order, locking, indirect-index sequencing, read/write side effects, or hardware state transitions.

## State Model

The state represented here is hardware register state, not C storage. Each non-`_BASE_IDX` macro names a register offset or config-space dword, and each `_BASE_IDX` macro selects the SOC15 register base instance, consistently `5` throughout this line range.

Several macros intentionally share the same numeric address because they name different bitfields or views within the same PCI config dword. Visible examples include `regNB_NBCFG1_NB_VENDOR_ID` and `regNB_NBCFG1_NB_DEVICE_ID` at `0x3fff7bfc0000`, `regBIFPLR0_2_COMMAND` and `regBIFPLR0_2_STATUS` at `0x3fff7bfc2401`, and paired PCIe control/status fields such as `regBIFPLR0_2_LINK_CNTL` and `regBIFPLR0_2_LINK_STATUS` at `0x3fff7bfc241a`. Bit interpretation depends on the matching shift/mask header.

The chunk also exposes index/data register pairs (`*_INDEX`, `*_DATA`, `*_INDEX_HI`) and mutex/index-data registers. Those imply indirect register access state and possible serialization requirements, but the locking and sequencing policy is outside this file.

## Dependencies

- Companion bitfield definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`. This offset header gives addresses only; it does not provide shifts, masks, or field semantics.
- AMDGPU implementation files use these symbols through SOC15 register access macros. For example, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` references `regBIF_BX0_PCIE_INDEX2` and `regBIF_BX0_PCIE_DATA2` from the same generated header family for indirect PCIe access. Similar NBIO versions also use `regBIF1_*` port constants for PCIe power and master controls.
- The macros depend on the generated address-block comments and base indices staying aligned with the ASIC register database. They are not self-describing enough to detect a wrong block base or wrong base index at compile time.
- Consumers must know which ASIC generation, NBIO instance, PCIe port, PF/VF decode window, and access path they are targeting. Many names differ only by instance prefix, such as `BIFP5`, `BIF1`, `BIF_BX2`, `BIF_BX_PF2`, `RCC_DEV0_2`, `RCC_DEV0_3`, `NB_NBCFG0`, and `NB_NBCFG1`.

## Risks

- The chunk begins and ends mid-block. A merged per-file view must join this report with adjacent chunks to avoid treating partial `BIFP5` and `BIFPLR0_2` coverage as complete.
- Duplicate numeric offsets are normal for packed PCI config dwords, but automated analysis that assumes one macro per address would report false collisions or lose aliases.
- All visible macros use `_BASE_IDX 5`, while earlier same-family access windows elsewhere in the file may use different base indices. A consumer using the wrong macro family could compile successfully while accessing the wrong hardware aperture.
- High-width constants such as `0x3fff7bfc2400` exceed 32-bit ranges. Tools that parse these macros into 32-bit integers may truncate addresses.
- Indirect access register pairs and mutex registers expose stateful access mechanisms, but the header cannot enforce serialization. Misordered writes to index/data registers or missing mutex handling could race with other users.
- Some block comments appear without macros in this line range, such as `nbio_iohub_nb_intSBdevindcfg0_devind_cfgdecp` and `nbio_iohub_iommu_l2ashdw_l2ashdw`. They are address-block metadata rather than usable APIs in this chunk.
- Hardware side effects are not visible from the offset names alone. Registers named for reset, error injection, trap programming, flush/invalidate request, mailbox, MSI-X vectors, and RAS action control are likely sensitive and require field-level documentation from the matching mask header and driver call sites.

## Unresolved Cross-Chunk References

- The `nbio_pcie1_bifp5_pciedir_p` block starts before line 19488. Earlier definitions for `regBIFP5_PCIEP_RESERVED`, scratch, port control, TX requester ID, lane status, error control, and initial RX control are outside this chunk.
- The `nbio_pcie0_bifplr0_cfgdecp` block continues after line 21941. The visible section stops at `regBIFPLR0_2_PCIE_MC_ENH_CAP_LIST_BASE_IDX`, so remaining MC/L1 PM and later capability/config macros must be covered by the next chunk.
- Field-level meaning for every register in this chunk depends on `nbio_7_7_0_sh_mask.h`, which is a separate source file and not part of this requested line range.
- Runtime behavior depends on AMDGPU call sites and SOC15 access helper definitions outside this header, especially for indirect index/data pairs, RAS handling, PCIe link programming, MSI-X setup, doorbell routing, and mailbox/IOV controls.
