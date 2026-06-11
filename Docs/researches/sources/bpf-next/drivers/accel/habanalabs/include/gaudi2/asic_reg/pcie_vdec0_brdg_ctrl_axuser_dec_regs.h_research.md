# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_dec_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_dec_regs.h`
Purpose: AXUSER override/configuration registers for the PCIe VDEC bridge’s decoder path.

Important symbols/configuration: exposes HB/LB transaction attributes: ASID, MMU bypass, strong ordering, no-snoop, write reduction, RD atomic, QoS, emem/page/core tags, end-to-end coord, read/write override words, LB coord/lock/override.

Dependencies: one of several nearly identical AXUSER blocks for different VDEC/MSI-X traffic classes.

Integration role: lets software stamp or override AXI sideband attributes on decoder-generated PCIe/VDEC bridge traffic.

Risks: attribute overrides can alter coherency, security, translation, and routing behavior. Consistency across read/write overrides matters.

Study notes: compare with the `MSIX_*` AXUSER headers; only the traffic source differs.
