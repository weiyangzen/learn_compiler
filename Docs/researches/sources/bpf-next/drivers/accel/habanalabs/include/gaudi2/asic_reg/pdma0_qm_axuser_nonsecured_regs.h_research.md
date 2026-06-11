# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_axuser_nonsecured_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_axuser_nonsecured_regs.h`
Purpose: AXUSER sideband-attribute block for non-secured PDMA0 QM traffic.

Important symbols/configuration: standard HB/LB sideband fields plus override words.

Dependencies: sister block to `pdma0_qm_axuser_secured_regs.h`; likely selected based on queue security domain.

Integration role: allows separate bus-attribute policy for non-secured QM accesses.

Risks: security split is explicit; mixing secured/non-secured programming paths would undermine intended isolation.

Study notes: another instance of the standard AXUSER register template.
