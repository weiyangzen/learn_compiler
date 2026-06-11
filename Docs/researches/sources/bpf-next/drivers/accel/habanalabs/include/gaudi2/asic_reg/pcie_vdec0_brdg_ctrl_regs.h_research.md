# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_regs.h`
Purpose: raw address map for the PCIe VDEC bridge-control block.

Important symbols/configuration: addresses for control/status groups mirrored by the masks file: clock gating, idle/graceful control, interrupt cause/mask, protocol settings, trace counters, per-flow interrupt/APB/MSI-X programming, AXI split control, termination responses, and last offending addresses.

Dependencies: semantic interpretation comes from `pcie_vdec0_brdg_ctrl_masks.h`; nearby AXUSER headers model sideband configuration for the flows controlled here.

Integration role: concrete MMIO programming surface for the PCIe VDEC bridge.

Risks: because the block spans fault handling, interrupt delivery, and protocol checking, writes here can change both observability and behavior.

Study notes: best consumed together with the masks file; the file layout shows natural subregions for VCD, L2C, NRM, and ABNRM paths.
