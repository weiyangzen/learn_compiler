## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

This chunk is a generated-style AMD NBIO 7.7.0 register offset header. It contains only preprocessor constants mapping symbolic register names to numeric offsets and matching `_BASE_IDX` constants, almost always `5`. The visible region covers PCIe/BIF, NBIO miscellaneous, RAS/parity, IOMMU L2A, RCC/NBIF, GDC, MSI-X, and PCI config-space-style register blocks.

Important symbol families include:

- `regBIFP5_*` and `regBIF1_*`: PCIe link, RX/TX, flow-control, link-training, strap, reset, performance counter, PRBS, and tracking registers.
- `regNB_*`, `regSB_*`, `regFASTREG_*`: NBIO northbridge/misc configuration, MMIO/DRAM windows, scratch registers, interrupt controls, trap request/response registers, and bridge config fields.
- `regPARITY_*`, `regRAS_*`, `reg*ACTION_CONTROL`, `reg*POISON*`: RAS/parity status, severity, counters, and action routing for PCIe/NBIF error conditions.
- `regL2_*`: IOMMU L2A performance, cache/TLB/hash/way controls, error rules, clock gating, page-size, and memory power-gating controls.
- `regBIF_BX2_*`, `regBIF_BX_PF2_*`, `regRCC_*`: NBIF/BIF indirect access, BIOS scratch, MMIO CAM, straps, endpoint/downstream PCIe controls, GPU IOV, VF access, doorbell, HDP coherency, mailbox, reset, BACO, and peer address mapping registers.
- `regGDC1_*`: GDC/NBIF doorbell ranges and power/clock management controls.
- `regRCC_DEV0_EPF0_1_GFXMSIX_*`: MSI-X vector table and PBA offsets.
- `regNB_NBCFG1_*`, `regBIFPLR0_2_*`: PCI configuration-space-like fields for vendor/device ID, command/status, class codes, bridge windows, PCIe capabilities, MSI, VC, AER, lane equalization, ACS, etc.

Dependencies are purely textual: users include this header to obtain symbolic offsets for register access helpers elsewhere. The header itself has no functions, types, includes, or executable logic in the visible chunk. Its integration role is ABI/hardware-facing: these constants must match the ASIC register map used by AMDGPU/NBIO code when reading or writing MMIO, indexed, SMN, PCI config, or indirect registers.

Several visible aliases intentionally share the same offset, likely representing fields packed into the same dword, such as vendor/device ID pairs, command/status pairs, DPA substate allocation fields, lane equalization pairs, and some DPA control/latency fields. Consumers must apply masks/shifts from companion headers or register definitions; these offset constants alone are insufficient for bit-level interpretation.

Risks are mostly data-integrity risks. A wrong numeric value or `_BASE_IDX` silently redirects hardware access. Repeated offsets are easy to mistake for duplicate-definition errors but may be valid packed-register aliases. The chunk begins mid-file and ends mid-definition, so include guards, surrounding address blocks, and remaining `regBIFPLR0_2_PCIE_ACS_CAP_BASE_IDX` context are not visible here. Do not treat this chunk as a complete compilable header.

Study notes: read names by address block first, then by subsystem. The comments give base-address context, while the macros expose the driver-facing register offset namespace. For debugging, group related offsets by prefix (`BIF1`, `NB`, `RAS`, `L2`, `RCC`, `BIFPLR0`) before searching call sites, because the same hardware concept appears through different decode paths and config spaces.
