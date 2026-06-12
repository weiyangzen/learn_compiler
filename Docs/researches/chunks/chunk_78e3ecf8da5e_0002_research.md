# Chunk Research: chunk_78e3ecf8da5e_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 2411-4859

## Scope

This chunk is a generated AMD NBIO 7.2.0 register-offset header segment. It contains only preprocessor constants: 2,365 `#define` entries in the requested range. There are no functions, structs, enums, executable statements, initialization routines, or direct control-flow constructs.

The range starts inside the `nbio_pcie0_bifplr1_cfgdecp` address block that begins before this chunk, then completes the `cfgBIFPLR1` PCI/PCIe configuration-space offset map and repeats the same BIFPLR layout for `cfgBIFPLR2` through `cfgBIFPLR6`. It then defines several NBIF/BIF/RCC/GDC MMIO-style register offset blocks, ending inside the `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` root-complex PCI config-space map at `regBIF_CFG_DEV0_RC0_SECONDARY_STATUS_BASE_IDX`.

## APIs And Exported Surface

The exported API is a macro namespace for register-address selection. Consumers include this header and use these constants with AMDGPU register access helpers, usually alongside sibling `*_sh_mask.h` headers that describe bit positions.

The two main macro forms are:

- `cfg*` constants, such as `cfgBIFPLR1_MSI_MSG_CNTL`, which encode PCI/PCIe configuration-space offsets without a visible `_BASE_IDX` companion in this range.
- `reg*` constants, such as `regGDC0_NBIF_GFX_DOORBELL_STATUS`, paired with `reg*_BASE_IDX` constants that select the register base/index aperture used by the driver register access layer.

Visible `cfgBIFPLR1` through `cfgBIFPLR6` families cover repeated PCIe port/root-port style configuration maps:

- Standard PCI header and bridge fields: vendor/device IDs, command/status, class/revision, bus numbers, I/O and memory window limits, ROM base, interrupt fields, and bridge control.
- PCI power-management and MSI/MSI-map capability offsets.
- PCIe base capability offsets: device, link, slot, root, and capability-2/link-2/slot-2 registers.
- Extended PCIe capability offsets: vendor-specific, VC, device serial number, AER, secondary PCIe, ACS, multicast, L1 PM substates, DPC/RP PIO, ESM, data-link feature, 16GT PHY, lane equalization, lane margining, CCIX, and CCIX transfer registers.

Visible `reg*` blocks expose lower-level NBIF/BIF/RCC/GDC register offsets:

- `regBIF_BX_PF0_*` and `regBIF_BX0_*` define PF/system decoder registers for indirect MMIO/RSMU/PCIe index-data access, BIOS scratch registers, interrupt controls, MMIO register CAM/remap registers, BME/atomic error status, doorbell aperture controls, HDP coherency flush/invalidate controls, transaction-pending status, address LUT controls, and BIF ring-buffer registers.
- `regRCC_STRAP0_*` defines RCC strap offsets for BIF-wide, port, and endpoint-function strap registers.
- `regRCC_DEV0_*` defines endpoint/downstream/device RCC control/status and error-reporting offsets, including config write-enable controls, interrupt controls, reset/status registers, hotplug status, port-indexing controls, and GFX MSI-X table/PBA offsets.
- `regGDC0_*`, `regOBFF_*`, and `regHST_*` define GDC, syshub clock, OBFF emulation, host-clock, doorbell-range, ATDMA, SDP, and DPM counter/control offsets.
- `regGDCSOC_*`, `regGDCSHUB_*`, and `regGDCNIC_*` define GDC RAS central/leaf error response, control, and status offsets.
- `regSHUB_*` defines SHUB/GDC reset-control offsets.
- `regBIF_CFG_DEV0_RC0_*` begins a root-complex PCI config-space map and includes the standard header through secondary-status offsets in this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows hardware address layout:

1. Continue `cfgBIFPLR1` from MSI/SSID and extended PCIe capabilities through CCIX transfer offsets.
2. Define full, mechanically repeated `cfgBIFPLR2` through `cfgBIFPLR6` PCIe configuration offset maps.
3. Switch to NBIF/BIF PF and system-decoder register blocks, then RCC strap, endpoint, downstream, device, and MSI-X blocks.
4. Switch to GDC, syshub, GDC RAS, and GDC reset address blocks.
5. Start the `regBIF_CFG_DEV0_RC0` root-complex config-space block and stop mid-map at `SECONDARY_STATUS`.

All behavior comes from external C code that uses these offsets to read, write, or compose register accesses.

## State And Data Model

This chunk models hardware state indirectly. It does not create or mutate software state. Each macro names an address or config-space offset where hardware or firmware maintains state.

Important state domains represented here include:

- PCIe configuration and capability state for multiple BIFPLR instances, including link/device/slot/root status, power-management state, MSI routing, AER status/logging, DPC/RP PIO error state, L1 PM substate controls, lane equalization, lane margining, 16GT PHY state, ESM, and CCIX state.
- NBIF/BIF access-path state, including index/data apertures, BIOS scratch communication fields, interrupt controls, MMIO CAM/remap windows, memory-type/address LUT controls, and ring-buffer pointers.
- Doorbell and HDP coherency state, including doorbell aperture selection/ranges and flush/invalidate request/done registers.
- RCC strap and endpoint/device state, including strap-derived configuration, hotplug, interrupt, error-reporting, reset/status, and MSI-X vector table/PBA state.
- GDC/syshub clock and reset state, including SDP controls, SHUB clock DPM counters/weights, host-clock controls, OBFF emulation, RAS leaf/central status, and reset controls.

`_BASE_IDX` values are part of the data model for `reg*` consumers. This chunk shows base indices `0`, `1`, `2`, `3`, and `5`, implying multiple register aperture classes even when the local offset is small or repeated.

## Dependencies

This chunk depends on file-level context outside the requested range:

- The include guard, generated-file disclaimer, and any surrounding file comments are outside this chunk.
- The beginning of `nbio_pcie0_bifplr1_cfgdecp` is before line 2411.
- The rest of `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` continues after line 4859.
- Field-level shift/mask definitions are not present here; consumers need the matching NBIO 7.2.0 `*_sh_mask.h` headers to safely update individual bits.
- Register access semantics come from AMDGPU driver helpers and AMD hardware specifications. This header only supplies numeric offsets and base-index selectors.

There are no local includes, function calls, type references, or compile-time conditionals in this chunk.

## Risks And Review Notes

- This is generated hardware metadata. Manual edits are high risk because a wrong offset or `_BASE_IDX` can direct a read/write to the wrong PCI config register, MMIO aperture, doorbell control, reset register, or RAS status register.
- The repeated `cfgBIFPLR1` through `cfgBIFPLR6` maps are pattern-heavy. They are easy to audit mechanically, but a single drifted offset in one instance could affect only one PCIe port and be difficult to catch with broad testing.
- Several names intentionally alias the same offset, for example MSI data/address variants and control/status pairs that share dword offsets. Consumers must combine these offsets with correct field masks and access widths.
- Operationally sensitive registers are present: reset controls, link controls/status, AER/DPC/RAS error controls, HDP flush/invalidate controls, doorbell apertures, MSI-X vector controls, and config write-enable controls. Incorrect writes can affect device enumeration, interrupt delivery, memory coherency, or link stability.
- `_BASE_IDX` is as important as the offset for `reg*` macros. Reusing a local offset with the wrong base index would silently target a different register space.
- The root-complex `regBIF_CFG_DEV0_RC0_*` block uses dword-style offsets such as `0x0007` for both `IO_BASE_LIMIT` and `SECONDARY_STATUS`; this is normal for packed PCI config registers but increases the risk of incorrect access width or field selection by consumers.

## Unresolved Cross-Chunk References

- Previous chunk: contains the start of `nbio_pcie0_bifplr1_cfgdecp`, including `cfgBIFPLR1_VENDOR_ID` through `cfgBIFPLR1_MSI_CAP_LIST`; this chunk begins at `cfgBIFPLR1_MSI_MSG_CNTL`.
- Previous chunk: contains the preceding `cfgBIFPLR0` map, useful for comparing the repeated BIFPLR pattern against `cfgBIFPLR1` through `cfgBIFPLR6`.
- Next chunk: continues `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` starting with `regBIF_CFG_DEV0_RC0_MEM_BASE_LIMIT` and the rest of the root-complex PCI/PCIe capability map.
- Sibling shift/mask chunks: needed to determine field widths, write-one-to-clear status bits, read-only status fields, and control-bit packing for the offsets named here.
- External AMDGPU source files: required to identify which of these offsets are actively used by runtime code versus generated but unused register definitions.
