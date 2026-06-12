# Chunk Research: chunk_d70a5c4169eb_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`
Line range: 8715-11694

## Scope

This chunk is a generated NBIO 7.0 register-default header segment. It contains only C preprocessor `#define` constants and generated `// addressBlock:` comments. There are no C functions, structs, enums, assignments, loops, conditionals, inline helpers, or include-guard directives visible in this range.

The range starts in the middle of `nbio_pcie0_bifp3_pciedir_p`, after the first 43 `smnBIFP3_*` defaults were defined in the previous chunk, then covers complete PCIe port, NB, IOMMU, IOAPIC, RAS, PSP-RAS, IOAGR, SST, shadow, and root-port config-default blocks. It ends inside `nbio_pcie0_bifplr3_cfgdecp`, at `smnBIFPLR3_2_ROOT_CNTL_DEFAULT`; the rest of the `BIFPLR3_2` capability defaults continue after this chunk.

## APIs And Data Defined

The public API surface is 2,776 compile-time register-default macros of the form `<register>_DEFAULT <hex-value>`. These are default values only; register addresses, offsets, field masks, and shifts are provided by sibling generated headers.

Major groups in this line range include:

- Continuation of `smnBIFP3_PCIE_*` link-control defaults, including LC state, link-management, strap, L1 PM substate, BCH ECC, HPGI, and performance counter defaults.
- Complete `smnBIFP4_*`, `smnBIFP5_*`, and `smnBIFP6_*` port-directory templates. Each has 72 defaults covering PCIe port control, TX/RX counters and credits, flow control, error injection, NAK/LTR capture, link control/training/width/speed, CDR/lane/equalization controls, link-management masks, straps, L1 PM substate, BCH ECC, HPGI, HCNT, and TXCLK performance count.
- `smnPCIE_*`, `smnSWRST_*`, `smnCPM_*`, `smnRSMU_*`, `smnLNC*`, and SMU/PG control defaults under `nbio_pcie0_pciedir`. This block provides common PCIe controller, reset, power-management, link counter, performance, PRBS, and SMU-facing defaults.
- Two `nbio_iohub_nb_nbcfg_nb_cfgdec` groups, with `smnNB_NBCFG_*` and later `smnNB_NBCFG2_*` names for northbridge config registers, SMN index/data windows, PCI arbitration, memory/DRAM window registers, and performance count controls.
- Shadow config blocks for IOMMU, PCIE0 shadow 0-6, and NBIF1 shadow 0-1. These define small repeated config-header, BAR, sub-bus, IO/memory base-limit, and bridge-control defaults.
- A large `nbio_iohub_nb_misc_misc_cfgdec` block covering NB/IOHC misc config, refclock, peer-to-peer, bus numbering, DRAM/MMIO windows, IOHC glue clock gating, programmable bridge remap, interrupt/NMI/SMI/SCI/GIC controls, AER, CAM, VDM, stall controls, gateway/control registers, MSI-X, GPUIOV, HDP flush, RCC/BIF PF fields, BACO, VDDGFX, scratch, and debug/performance defaults.
- RAS and PSP-RAS config blocks defining leaf, bridge, parity, poison, correctable/uncorrectable counter, memory-control, CAKE, NBIF, SHUB, poison-status, RAS-control, and PSP-facing RAS defaults.
- Device-indirect, dummy, IOMMU indirect, IOAPIC indirect, and PCIe root-complex bridge indirect config blocks. These are mostly compact index/data/header templates.
- IOMMU L2, L2 index, L2B shadow, L2B PSP, L1 PCIE0, L1 IOAGR, L1 shadow, L1 PSP, L2A, L2A shadow, SMMU MMIO, and L2 MMIO blocks. These include PCI config identity/capability defaults, SMMU ID registers, control words, command queues, event/error queues, TLB controls, fault logging, interrupt controls, L1/L2 performance counters, privilege/security controls, clock gating, stall controls, and PSP/shadow views.
- IOAPIC config and shadow defaults, including ID/version/arbitration, interrupt table windows, EOI, index/data, configuration, and IRQ-pin assertion registers.
- `smnIOAGR_*` IOAGR config defaults for configuration headers, command/status, interrupt routing, MSI/MSI-X, memory ranges, PCIe capabilities, AER, lane equalization, ACS, multicast, DPC/RP-PIO, and ESM-like extension blocks.
- SST0 and SST1 core config defaults for PCI header, BAR, subsystem ID, base address, feature, and MSI capability registers.
- `smnBIFPLR0_2_*`, `smnBIFPLR1_2_*`, and `smnBIFPLR2_2_*` complete root-port/link-register config templates, plus the first 40 `smnBIFPLR3_2_*` defaults. The complete templates cover PCI/PCIe bridge header fields, PM/MSI/SSID, vendor-specific capability, VC, serial number, AER, secondary PCIe, lane equalization, ACS, multicast, L1 PM substate, DPC, RP-PIO, and ESM defaults.

Most values are zero: 2,245 of the 2,776 defines in this range are `0x00000000`. The 531 non-zero defaults are the meaningful reset-contract values for capability-list topology, link capabilities/status, bridge windows, controller/reset controls, error masks/severity, clock gating, QoS, IOMMU/SMMU identity/control fields, IOAPIC versioning, lane equalization, and virtualization/doorbell/HDP behavior.

Representative non-zero defaults include:

- PCIe port/link values such as `PCIEP_PORT_CNTL` `0x00010009`, `PCIE_TX_CNTL` `0x00508000`, `PCIE_TX_REQUEST_NUM_CNTL` `0x02000000`, `PCIE_TX_REPLAY` `0x00900003`, `PCIE_TX_CREDITS_FCU_THRESHOLD` `0x03330333`, `PCIE_FC_P` `0x00000208`, `PCIE_FC_NP` `0x00000202`, `PCIE_ERR_CNTL` `0x00000500`, `PCIE_RX_CNTL` `0x01084000`, `PCIE_LC_CNTL` `0x40010030`, `PCIE_LC_TRAINING_CNTL` `0x94009880`, `PCIE_LC_LINK_WIDTH_CNTL` `0xda800006`, `PCIE_LC_N_FTS_CNTL` `0x00ff820c`, and `PCIE_LC_SPEED_CNTL` `0x04400100`.
- Common PCIe-controller and reset values such as `smnPCIE_CNTL_DEFAULT` `0x80e31000`, `smnPCIE_CONFIG_CNTL_DEFAULT` `0x0800010f`, `smnPCIE_CNTL2_DEFAULT` `0x0e000109`, `smnPCIE_LC_PM_CNTL_DEFAULT` `0x76543210`, `smnSWRST_GENERAL_CONTROL_DEFAULT` `0x02001002`, `smnSWRST_CONTROL_0_DEFAULT` `0x5600ff00`, `smnSWRST_CONTROL_1_DEFAULT` `0xc220ffff`, and `smnCPM_CONTROL_DEFAULT` `0x0080da00`.
- NB/IOHC defaults such as `smnIOHC_REFCLK_MODE_DEFAULT` `0x00000002`, `smnCFG_IOHC_PCI_DEFAULT` `0x00000001`, `smnSB_LOCATION_DEFAULT` `0x00020001`, `smnIOHC_GLUE_CG_LCLK_CTRL_0_DEFAULT` `0xffc00100`, programmable bridge remap values `0x00000009` through `0x00000042`, and `smnIOHC_INTR_CNTL_DEFAULT` `0x0000ff00`.
- IOMMU/SMMU values such as vendor/device IDs `0x00001022` and `0x000015d1`, `IOMMU_CAP_MISC` `0x00003000`, `IOMMU_CONTROL_W` `0x00002b01`, `IOMMU_MMIO_CONTROL0_W` `0x62201ada`, SMMU ID registers like `0x2d4f7fbf`, `0x0e739c10`, and `0x00000075`, plus repeated L1/L2 queue, control, and performance defaults.
- Root-port config defaults such as `INTERRUPT_LINE` `0x000000ff`, `PCIE_CAP_LIST` `0x0000a000`, `PCIE_CAP` `0x00000002`, `DEVICE_CNTL` `0x00002810`, `LINK_CAP` `0x00011c03`, `LINK_STATUS` `0x00000001`, `LINK_CAP2` `0x0000000e`, `LINK_CNTL2` `0x00000003`, `MSI_CAP_LIST` `0x0000c000`, VC resource defaults `0x000000fe` and `0x00000002`, AER masks/severity, and lane equalization defaults `0x00007f7f`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order, grouped by `addressBlock` comments.

The practical consumer flow is indirect:

1. AMDGPU/NBIO code includes `nbio_7_0_default.h` alongside matching offset, mask, and SMN address headers.
2. Runtime code or generated tables select a `*_DEFAULT` macro for a register's expected reset value or initialization baseline.
3. Separate register-access code uses companion address and field metadata to read, compare, program, restore, or debug NBIO hardware state.

The repeated port, shadow, device-indirect, IOMMU, SST, and root-port groups imply loops or table-driven consumers outside this header. This chunk itself does not encode any iteration over BIF ports, root ports, queues, lanes, vectors, or IOMMU instances.

## State And Data Effects

This chunk has no mutable C state and performs no hardware reads or writes. It affects compilation by adding macro names to the translation unit's preprocessor namespace.

The hardware state modeled by these constants includes:

- PCIe port and controller reset state, including link training, link width/speed, low-power substates, straps, PRBS counters, performance counters, reset control, and SMU/power-management interaction points.
- NB/IOHC global configuration state, including bus numbering, memory windows, interrupt controls, remap controls, clock gating, fabric/glue controls, HDP flush, VDDGFX/BACO, mailbox-like windows, scratch/debug registers, and performance counters.
- PCIe/IOMMU/IOAPIC shadow and indirect access windows, including index/data pairs and bridge/header defaults.
- IOMMU/SMMU state across L1, L2, shadow, PSP, MMIO, and IOAGR-facing blocks, including identities, capability fields, command/event/error queue controls, TLB and fault logs, interrupt controls, security/privilege controls, and performance/stall controls.
- RAS and PSP-RAS state for poison, parity, leaf/cake/NBIF/SHUB, correctable/uncorrectable counters, and PSP-visible RAS control/status.
- Root-port PCIe configuration-space state for BIFPLR0-3, including bridge headers, PCIe/MSI/SSID/vendor/VC/AER/secondary/ACS/MC/L1 PM/DPC/RP-PIO/ESM capability defaults.

Changing these macros would not mutate hardware at include time, but it can change later driver behavior wherever a consumer uses defaults for programming, reset restore, register comparison, diagnostic dumps, or generated table construction.

## Dependencies

- Direct include users visible in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- Matching generated headers in the same directory provide the missing metadata: `nbio_7_0_offset.h`, `nbio_7_0_sh_mask.h`, and `nbio_7_0_smn.h`.
- Prefixes are part of the generated API contract. `smn*` names indicate SMN-addressed/generated NBIO symbols in this chunk; field-level access requires matching masks/shifts elsewhere.
- The address-block comments are not compiled, but they are useful generated metadata for grouping defaults by hardware block and for aligning this default header with the corresponding offset/mask/SMN headers.
- Runtime dependencies, including AMDGPU register access helpers, NBIO 7.0 initialization/reset code, PCIe link-management code, IOMMU code, RAS handlers, and power-management code, are outside this header.

## Risks And Invariants

- Numeric fidelity is the main invariant. These values are hardware reset/default contracts for NBIO 7.0; incorrect manual changes can silently alter PCIe link setup, IOMMU/SMMU behavior, RAS/error handling, reset sequencing, interrupt routing, clock gating, or root-port config topology.
- Macro spelling is API. Generated consumers or token-pasting logic may depend on exact names such as `smnBIFP6_PCIE_LC_CNTL7_DEFAULT`, `smnIOMMU_L1SHDW_IOAGR_*`, or `smnBIFPLR2_2_PCIE_LANE_15_EQUALIZATION_CNTL_DEFAULT`.
- Repetition does not imply interchangeability. BIFP4-6 look template-identical, BIFPLR0-2 are complete repeated templates, and many IOMMU/L1/L2/shadow groups have similar names, but values and block order must remain aligned with the hardware register database.
- Zero defaults are meaningful reset-state data. Treating zero-valued macros as absent would lose valid register defaults for status, counters, logs, masks, BARs, windows, and shadow registers.
- Capability-list and enhanced-capability-list defaults encode PCIe config-space topology. Changing one list pointer or capability default can make the generated root-port capability chain inconsistent with companion offset and mask headers.
- The chunk boundaries are incomplete at both ends. Analysis of this range alone cannot validate the full `BIFP3` port template or the full `BIFPLR3_2` root-port template.
- The duplicate address-block names later in the chunk, such as another `nbio_iohub_nb_nbcfg_nb_cfgdec` and `nbio_iohub_iommu_l2_iommul2cfg`, represent distinct generated macro-name families with `_2`-style names, not accidental duplicate definitions in this range.

## Unresolved Cross-Chunk References

- Lines before 8715 define the start of `nbio_pcie0_bifp3_pciedir_p`, including `smnBIFP3_PCIEP_RESERVED_DEFAULT` through `smnBIFP3_PCIE_LC_STATE2_DEFAULT`.
- Lines after 11694 define the remainder of `nbio_pcie0_bifplr3_cfgdecp`, including root status/capability, PCIe capability 2, MSI/SSID, vendor-specific, VC, AER, secondary PCIe, lane equalization, ACS, MC, L1 PM, DPC, RP-PIO, and ESM defaults.
- The include guard opening, file license, earlier NBIO 7.0 macro families, and final closing `#endif` are outside this requested range.
- Field meanings for non-zero constants require `nbio_7_0_sh_mask.h`; address resolution requires `nbio_7_0_offset.h` and `nbio_7_0_smn.h`.
- Actual runtime code paths that decide which defaults are written, restored, checked, or ignored are outside this generated header.
- The upstream hardware register database or generator that produced these defaults is not visible here, so the authoritative reason for individual opaque constants, block ordering, and repeated template differences remains external.
