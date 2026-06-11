# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma1_qm_axuser_nonsecured_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma1_qm_axuser_nonsecured_regs.h`
Address map for `DCORE0_EDMA1_QM_AXUSER_NONSECURED`. It mirrors the EDMA0 non-secured QMAN AXUSER block exactly, but at a different base. Dependencies and role are the same: shared AXUSER semantics, queue-manager non-secure AXI user metadata programming. Risk is cross-instance misprogramming due to nearly identical symbol structure.
