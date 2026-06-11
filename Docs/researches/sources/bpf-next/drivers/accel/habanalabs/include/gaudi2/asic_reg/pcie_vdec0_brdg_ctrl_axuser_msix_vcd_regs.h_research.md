# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_vcd_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_vcd_regs.h`
Purpose: AXUSER attribute block for VCD MSI-X flow in the PCIe VDEC bridge.

Important symbols/configuration: same standard AXUSER control set.

Dependencies: tied to VCD interrupt traffic in the bridge-control complex.

Integration role: controls how VCD-originated MSI-X transactions are tagged on the bus.

Risks: same as sibling AXUSER blocks; especially sensitive if ASID/MMU-bypass settings differ from other interrupt sources.

Study notes: together, the five AXUSER headers describe a policy matrix for decoder and per-interrupt-class traffic.
