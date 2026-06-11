# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_qm_axuser_nonsecured_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_qm_axuser_nonsecured_regs.h`
Address map for `DCORE0_EDMA0_QM_AXUSER_NONSECURED` (`AXUSER`). It exposes the usual AXUSER configuration set for a non-secured QMAN path: ASID, MMU bypass, ordering, snoop, reduction, atomic, QoS, E2E coordinates, and override registers. Dependency is on shared AXUSER field semantics rather than a local mask file in this prompt. Integration role is configuring queue-manager-side AXI user metadata for non-secured transactions. Risk is that “nonsecured” is only encoded in the block name; nothing in this header enforces correct usage.
