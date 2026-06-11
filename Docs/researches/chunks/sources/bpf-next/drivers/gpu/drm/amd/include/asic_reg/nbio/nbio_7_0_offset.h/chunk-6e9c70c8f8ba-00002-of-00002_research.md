## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`

This chunk is a register-offset header for AMD NBIO 7.0 hardware blocks. It contains only preprocessor constants: no functions, structs, includes, or executable logic are visible. The values map symbolic register names to offsets and, for MMIO-style registers, companion `_BASE_IDX` selector constants.

Important symbol groups:

- `cfgBIFPLR1_0_*` through `cfgBIFPLR6_0_*`: repeated PCIe root-port configuration-space offsets. Each block defines standard PCI/PCIe fields such as vendor/device IDs, command/status, bridge window registers, MSI, PCIe capabilities, AER, ACS, multicast, L1 PM substates, DPC, RP PIO logs, and ESM capability/status/control registers.
- `mmport_[a-d]_*`: debug MM port address/data-low/data-high registers under `nbio_dbgu0_dbgudec`.
- `mmIOMMU_MMIO_*`: IOMMU MMIO register offsets for device table bases, command/event/PPR/GA buffers, control/status, MSI, MARC regions, SMI filters, hardware error registers, and counter banks.
- `mmMM_INDEX`, `mmMM_DATA`, `mmMM_INDEX_HI`, `mmPCIE_INDEX`, `mmPCIE_DATA`, `mmSYSHUB_INDEX`, `mmSYSHUB_DATA`: indexed access portals used by surrounding driver code to reach indirect register spaces.
- `mmBIOS_SCRATCH_*` and `mmSBIOS_SCRATCH_*`: BIOS/system BIOS scratch register offsets.
- `mmEP_PCIE_*`, `mmDN_PCIE_*`, `mmRCC_*`, `mmBIF_*`: PCIe endpoint/downstream, RCC, BIF, doorbell, mailbox, reset, BACO, coherency flush, peer FB offset, and GPUIOV-related register offsets.
- `mmGFXMSIX_*`: MSI-X vector address/data/control and PBA offsets for graphics interrupt routing.
- `ixSYSHUB_MMREG_IND_*`: syshub indirect-register addresses, including clock-domain controls, QoS/class controls, clock gating, transaction idle, NIC400 fabric registers, and scratch/mask registers.

Dependencies are implicit: users of this header need the AMDGPU register access infrastructure that interprets `mm*` offsets plus `_BASE_IDX`, and PCI configuration helpers or indirect-access helpers for `cfg*`/`ix*` style constants. This file itself has no visible dependency declarations in the chunk.

Integration role: the header provides ABI-like hardware naming stability between the driver source and NBIO 7.0 register layout. Call sites can use symbolic names instead of raw offsets when programming PCIe, IOMMU, syshub, doorbell, mailbox, interrupt, reset, and power-management behavior.

Risks and gotchas:

- Several symbols intentionally share the same offset, e.g. `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` at `0x00a8`, plus DPA substate fields sharing offsets. Consumers must know field width/layout from matching mask/shift headers or hardware docs.
- `_BASE_IDX` is part of the address identity. Same numeric offset can refer to different register spaces when the base index differs.
- The repeated `cfgBIFPLR*_0_*` blocks are structurally identical in this chunk; manual edits are error-prone and should be generated or compared mechanically.
- The chunk begins mid-file and ends at `#endif`; header guards, generation comments, and earlier offset blocks are not visible, so completeness cannot be assessed from this excerpt alone.

Study notes: read this file alongside the corresponding `*_sh_mask.h` file and the AMDGPU register access macros. For compiler or tooling work, treat these as constant macro definitions with hardware-significant names; preserving exact numeric values and names matters more than local C semantics.
