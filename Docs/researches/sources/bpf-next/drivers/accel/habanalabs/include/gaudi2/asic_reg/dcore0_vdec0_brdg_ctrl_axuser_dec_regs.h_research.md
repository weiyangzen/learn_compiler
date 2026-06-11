# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_dec_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_dec_regs.h`
- Purpose: AXUSER register map for the VDEC bridge controller’s decoder client path.
- Important symbols: standard `HB_*`, `E2E_COORD`, override low/high pairs, and `LB_*`.
- Dependencies/integration: used to tune decoder-generated AXI metadata on the bridge’s high- and low-bandwidth interfaces.
- Risks/study notes: functionally identical schema to other AXUSER clients with a different base address; per-client divergence in software defaults is the main maintenance hazard.
