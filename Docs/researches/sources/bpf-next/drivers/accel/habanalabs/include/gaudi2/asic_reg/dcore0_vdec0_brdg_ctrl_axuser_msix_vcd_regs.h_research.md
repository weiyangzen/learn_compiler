# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_msix_vcd_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_msix_vcd_regs.h`
- Purpose: AXUSER register map for the VCD MSI-X client on the VDEC bridge.
- Important symbols: same AXUSER schema as sibling MSI-X and decoder blocks.
- Dependencies/integration: used when VCD-related interrupt/completion traffic needs its own AXI metadata settings.
- Risks/study notes: another replicated block where correctness depends on selecting the right base address for the right client.
