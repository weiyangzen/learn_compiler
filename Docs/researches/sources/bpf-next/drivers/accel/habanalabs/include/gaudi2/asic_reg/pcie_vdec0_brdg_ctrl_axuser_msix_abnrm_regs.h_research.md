# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_abnrm_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_abnrm_regs.h`
Purpose: AXUSER attribute registers for abnormal MSI-X flow in the PCIe VDEC bridge.

Important symbols/configuration: same HB/LB attribute set as the decoder AXUSER block.

Dependencies: tied to the abnormal interrupt path; complements masks/registers in the main bridge-control block.

Integration role: allows MSI-X abnormal-event traffic to carry dedicated translation/order/QoS metadata.

Risks: path-specific overrides can make interrupt behavior diverge subtly from normal flows.

Study notes: structurally identical template block; only the address region and traffic class name change.
