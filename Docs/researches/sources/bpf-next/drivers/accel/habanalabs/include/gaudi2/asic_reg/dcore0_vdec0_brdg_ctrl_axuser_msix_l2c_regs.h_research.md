# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_msix_l2c_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_msix_l2c_regs.h`
- Purpose: AXUSER programming surface for the VDEC bridge L2C MSI-X path.
- Important symbols: `HB_ASID`, ordering/snoop controls, QoS, end-to-end coord, and LB override/lock fields.
- Dependencies/integration: allows independent AXI-user metadata policy for L2C interrupt/completion traffic.
- Risks/study notes: all semantics are inferred from naming only; software should treat these blocks as separate routing endpoints even though the register schema is identical.
