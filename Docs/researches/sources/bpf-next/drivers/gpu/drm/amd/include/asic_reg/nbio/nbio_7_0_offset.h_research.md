# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h/chunk-6e9c70c8f8ba-00001-of-00002_research.md` |
| 2 | 262144-495783 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h/chunk-6e9c70c8f8ba-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6e9c70c8f8ba-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`

This is a generated-style AMD NBIO 7.0 register-offset header. The visible chunk contains only license text, an include guard (`_nbio_7_0_OFFSET_HEADER`), address-block comments, and many `#define` constants mapping symbolic PCI/NBIO/IOMMU register names to offsets.

Important visible groups include `cfgNB_NBCFG0_NB_*` northbridge config registers, `cfgIOMMU_L2_0_*` IOMMU L2 config registers, PCIe root-complex blocks such as `cfgBIF_CFG_DEV0_RC0_*`, `cfgBIF_CFG_DEV1_RC0_*`, dummy PCIe config blocks, endpoint function blocks for `DEV0_EPF0` through `DEV0_EPF7`, `DEV1_EPF0` through `DEV1_EPF2`, and the start of `cfgBIFPLR0_0_*`. Most address blocks show `base address: 0x0`, so the constants are offsets within their decoded config spaces.

The symbols cover standard PCI config fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs, capability pointers), PCIe capability structures, MSI/MSI-X, AER, ACS/ATS/PASID/SR-IOV/LTR/ARI, and AMD GPU IOV vendor-specific registers such as `*_GPUIOV_*`, VF frame-buffer allocation registers, scheduler dwords, and mailbox/context fields. Some offsets intentionally alias depending on capability mode, for example MSI address/data/mask fields sharing offsets such as `0x00a8`, `0x00ac`, and `0x00b0`.

There are no C functions, structs, includes, or runtime dependencies in the visible chunk. Its integration role is as a low-level ABI/hardware-description include for code that needs stable symbolic names for NBIO/PCIe config-space accesses. Consumers must supply the actual register access mechanism and choose correct width/space semantics.

Risks are typical for register headers: offsets appear byte-oriented because fields occur at `0x0002`, `0x0006`, etc., so treating them as dword indices would be wrong. The generic `cfgVENDOR_ID`, `cfgDEVICE_ID`, and related `cfg*` names in the DEV0 EPF0 block can collide with other headers or obscure which function block is being addressed. The commented-out `cfgBIF_CFG_DEV0_EPF0_*` aliases suggest a deliberate naming replacement, so re-enabling or duplicating them could cause namespace churn. The chunk ends mid-definition at `cfgBIFPLR0_0_PCIE_TLP_PREFIX_LOG3`, so the complete macro value and file terminator are not visible here.

### Chunk 2: `chunk-6e9c70c8f8ba-00002-of-00002`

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
