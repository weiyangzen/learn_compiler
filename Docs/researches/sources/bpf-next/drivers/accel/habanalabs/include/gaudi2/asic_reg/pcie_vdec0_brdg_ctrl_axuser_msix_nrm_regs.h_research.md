# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_nrm_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_nrm_regs.h`
Purpose: AXUSER attribute block for normal MSI-X flow in the PCIe VDEC bridge.

Important symbols/configuration: same HB/LB sideband attribute registers and override words as sibling AXUSER blocks.

Dependencies: complements normal interrupt-flow control in the bridge.

Integration role: configures translation/coherency metadata on standard MSI-X traffic.

Risks: mismatched settings versus abnormal/VCD/L2C paths could complicate debugging and security posture.

Study notes: same structural template; only traffic-class naming differs.
