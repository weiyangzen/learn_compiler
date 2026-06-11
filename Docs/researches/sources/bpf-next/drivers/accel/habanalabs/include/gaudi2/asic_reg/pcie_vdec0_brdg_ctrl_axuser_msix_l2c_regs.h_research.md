# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_l2c_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_l2c_regs.h`
Purpose: AXUSER attribute block for L2C MSI-X flow through the PCIe VDEC bridge.

Important symbols/configuration: same ASID/MMU/QoS/order/override register set.

Dependencies: part of the VDEC bridge interrupt-routing subsystem.

Integration role: specializes AXI sideband attributes for L2C-related MSI-X traffic.

Risks: same override/security risks as the other AXUSER headers.

Study notes: the repeated AXUSER schema across files suggests common helper code could program them generically with different bases.
