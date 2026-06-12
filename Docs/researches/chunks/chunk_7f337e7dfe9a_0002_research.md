# Chunk Research: chunk_7f337e7dfe9a_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`  
Line range: 2882-5826

## Scope

This chunk is a generated AMD NBIO 7.0 register-default header segment. It contains 2,789 C preprocessor `#define` constants, all following the `<register>_DEFAULT` pattern with 32-bit hexadecimal reset/default values. There are no functions, structs, enums, includes, declarations, executable statements, or field mask/shift definitions in this line range.

The chunk starts in the tail of the `cfgBIFPLR4_0` PCIe port-layer configuration block, covering multicast, L1 PM substate, DPC, root-port PIO, and ESM defaults that began in the previous chunk. It then covers full default blocks for `cfgBIFPLR5_0` and `cfgBIFPLR6_0`, debug MM ports, GDC, SYSHUB direct registers, SION QoS/timing registers, GDC reset/RAS, IOMMU L2 MMIO, IOAPIC MMIO/index windows, NBIF root-complex and endpoint PCI configuration spaces, RCC/BIF control blocks, power-function-controller restore blocks, reset/RAS blocks, and endpoint functions EPF0 through part of EPF7. The chunk ends at `smnBIF_CFG_DEV0_EPF7_1_MSIX_MSG_CNTL_DEFAULT`, so the rest of EPF7 continues after this range.

## APIs And Register Surface

The exported API is a macro namespace of hardware reset/default values. Consumers pair these defaults with register address macros from companion NBIO headers and, where needed, bitfield masks/shifts from sibling generated headers.

Major visible macro families include:

- `cfgBIFPLR4_0`, `cfgBIFPLR5_0`, and `cfgBIFPLR6_0`: PCIe port-layer config-space defaults for standard PCI headers, bridge fields, power management, PCIe capabilities, MSI/SSID, vendor-specific and virtual-channel extended capabilities, device serial number, advanced error reporting, secondary PCIe, lane equalization for lanes 0-15, ACS, multicast, L1 PM substate, DPC, root-port PIO, and ESM.
- `mmport_[a-d]_*`: DBGU MM port address/data low/high defaults.
- `smnGDC0_*`, `smnSYSHUB_MMREG_DIRECT_*`, and `smnSION_*`: GDC SDP/doorbell/misc controls, SYSHUB deep-sleep/clock-gating/QoS/NIC400 controls, and SION client read/write/request burst target and time-slot defaults.
- `smnIOMMU_L2MMIO0_*`: IOMMU device-table, command, event, PPR, GA log, MSI, MARC, queue head/tail pointer, status, autoreply, overflow, and performance-counter bank defaults.
- `smnIOAPIC*` and `smnREDIRECTION_TABLE_ENTRY_*`: IOAPIC index/data, IRQ assertion/EOI, ID/version/arbitration, and 32 redirection table entry low/high defaults.
- `smnBIF_CFG_DEV0_RC1_*` and `smnBIF_CFG_DEV1_RC1_*`: root-complex PCI/PCIe config defaults, including bridge windows, PCIe link/device capabilities, MSI, AER, secondary PCIe, lane equalization, ACS, and multicast.
- `smnBIF_BX_PF0_*`, `smnRCC_*`, `smnSHADOW_*`, `smnSUC_*`, `smnBIFC_*`, `smnNBIF_*`, and `smnSMN_*`: PF MMIO index/data windows, BIOS/SBIOS scratch registers, interrupt controls, graphics MMIO CAM/remap windows, RCC endpoint/downstream port controls, DPA/LTR/PME defaults, shadow bridge registers, miscellaneous BIF/NBIF/SMN controls, power-gating controls, performance counters, GMI completion-buffer controls, and doorbell/global aperture defaults.
- `smnRCC_PFC_*`: repeated power-function-controller restore defaults for AMDGFX, AMDGFXAZ, PSP, USB3 ports, ACP, AZ, MP2, SATA, and GBE ports.
- `smnHARD_RST_CTRL`, `smnRSMU_SOFT_RST_CTRL`, `smnDEV*_PF*_FLR_RST_CTRL`, `smnDEV*_PF*_D3HOTD0_RST_CTRL`, and related BIF reset/interrupt/D-state defaults.
- `smnBIF_RAS_*`: BIF RAS leaf and IOHUB interrupt-control defaults.
- `smnBIF_CFG_DEV0_EPF0_2_*`, `EPF1_1_*`, and `EPF2_1_*` through visible `EPF7_1_*`: endpoint-function PCI/PCIe config defaults, including BARs, PM, PCIe device/link, MSI/MSI-X, SATA capability placeholders, vendor-specific/AER/BAR/power-budget/DPA/ACS/ARI capabilities, with EPF0 and EPF1 also exposing richer SR-IOV, ATS, PASID, PRI, TPH, multicast, and LTR defaults.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows generated address-block order:

1. Finish the `cfgBIFPLR4_0` PCIe capability defaults inherited from the previous chunk.
2. Emit two parallel PCIe port-layer blocks for `cfgBIFPLR5_0` and `cfgBIFPLR6_0`.
3. Move through NBIO infrastructure blocks: DBGU, GDC, SYSHUB, SION, GDC reset/RAS, IOMMU, and IOAPIC.
4. Emit root-complex PCI config defaults for device 0 and device 1.
5. Emit PF/system/RCC/BIF control, shadow, miscellaneous, PFC, reset, and RAS defaults.
6. Emit endpoint-function PCI config defaults from EPF0 through the visible prefix of EPF7.

Runtime code supplies behavior by including this header, selecting a register address elsewhere, and using the `_DEFAULT` literal as reset metadata, initialization data, comparison data, or documentation of hardware reset state.

## State And Invariants

- This chunk defines no mutable software state. It encodes expected hardware reset/default register contents.
- Most defaults are `0x00000000`, but nonzero values identify meaningful reset state for PCIe capabilities, link capability/status, MSI capability presence, AER masks/severity, lane equalization, SYSHUB QoS/clock controls, IOMMU upper base defaults, IOAPIC redirection masking, reset control, DPA power allocation, BACO timers, VDDGFX aperture windows, doorbell apertures, and BIF/NBIF power controls.
- Repeated blocks are intentional hardware instances, not duplicate dead code. Examples include port layers 5/6, IOAPIC redirection entries 0-31, IOMMU counter banks and slots, root complexes dev0/dev1, PFC restore blocks by function, reset controls by device/PF, and endpoint functions EPF0-EPF7.
- PCI/PCIe config defaults follow capability-list layouts. Values such as `PCIE_CAP_LIST_DEFAULT`, `PCIE_CAP_DEFAULT`, `LINK_CAP_DEFAULT`, `LINK_STATUS_DEFAULT`, `LINK_CAP2_DEFAULT`, `LINK_CNTL2_DEFAULT`, `MSI_CAP_LIST_DEFAULT`, and extended capability list defaults encode visible config-space topology and should stay synchronized with the matching address and field metadata.
- Reset and power-management defaults are operationally sensitive. FLR/D3hot-D0 reset controls, hard/soft reset controls, interrupt masks, BACO exit timers, PME restore data, DPA substate power allocation, and LTR controls represent hardware sequencing assumptions even though this header has no executable code.
- IOMMU defaults include queue bases, event/PPR/GA log bases, status, MARC translation windows, MSI registers, and counter selectors. The macro values alone do not document enable bits, queue sizes, memory units, or ordering requirements.

## Dependencies

- The rest of `nbio_7_0_default.h` provides the include guard, preceding defaults, and later defaults outside this chunk.
- Companion generated NBIO 7.0 headers are needed to make these defaults actionable: address/offset definitions in `nbio_7_0_d.h`-style headers and bitfield layouts in `nbio_7_0_sh_mask.h`-style headers.
- AMDGPU NBIO, PCIe, IOMMU, reset, RAS, power-management, SR-IOV, and doorbell code are the likely runtime consumers. This chunk does not identify the call sites.
- Semantic meaning depends on AMD NBIO 7.0 register metadata and PCI/PCIe/IOMMU specifications. The header names expose register identity and default values but not access permissions, write-one-to-clear behavior, latch behavior, reset domains, firmware ownership, or valid programming sequences.

## Risks

- Manual edits are high risk because these macros are generated hardware ABI data. A changed default can silently alter reset comparison, initialization, firmware handoff, virtualization, PCIe capability presentation, IOMMU setup, interrupt routing, or power/reset behavior.
- The chunk starts mid-block in `cfgBIFPLR4_0`; earlier standard PCIe and capability defaults for that port layer are outside the range.
- The chunk ends mid-block in `smnBIF_CFG_DEV0_EPF7_1`; later MSI-X table/PBA, SATA, vendor-specific, AER, BAR, power-budget, DPA, ACS, and ARI defaults for EPF7 are outside the range.
- Many macros differ only by small instance identifiers such as `RC1`, `EPF0_2`, `EPF1_1`, `EPF2_1`, device number, PF number, lane number, counter bank, or port name. Mechanical renaming or deduplication can easily bind a default to the wrong hardware function.
- Defaults for side-effect-prone registers do not describe whether software should write them directly. Reset controls, interrupt masks/status, queue pointers, IOAPIC redirection entries, MSI registers, IOMMU bases, and power-gating controls need downstream sequencing rules.
- Nonzero capability-list and extended-capability-list defaults encode linked PCIe capability structures. A mismatch with address offsets or companion field definitions can produce invalid config-space enumeration even if the C code compiles.

## Unresolved Cross-Chunk References

- Previous chunk: required to complete the `cfgBIFPLR4_0` port-layer block and the file-level context before line 2882.
- Next chunk: required to complete `smnBIF_CFG_DEV0_EPF7_1` after `MSIX_MSG_CNTL_DEFAULT` and to cover any following NBIO defaults.
- Companion headers: required for register addresses, offsets, masks, shifts, and any enum-like field values.
- Runtime users: not visible in this default header. Inspection of AMDGPU NBIO/IOMMU/PCIe/RAS/reset/SR-IOV code is needed to determine which defaults are used for initialization, reset verification, firmware table generation, or documentation only.
- Hardware documentation: needed for access attributes, reset-domain ownership, clock/power sequencing, field units, and valid nonzero encodings in blocks such as IOMMU, RCC/DPA/LTR, IOAPIC, FLR/D3hot-D0 reset, and PCIe extended capabilities.
