# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma1_qm_axuser_nonsecured_regs.h

Source group: `group-001005-ade6925e20c1`
Grouped report: `Docs/researches/groups/group-001005-ade6925e20c1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma1_qm_axuser_nonsecured_regs.h`
- Auto-generated MMIO address map for the `PDMA1_QM_AXUSER_NONSECURED` block, paralleling the AXUSER/context programming style of the core-context header but for a non-secured QM-facing instance.
- Important registers mirror the same categories: ASID, MMU bypass, ordering/snoop/atomic/QoS, end-to-end coordination, HB read/write overrides, and LB override/lock controls.
- Integration-wise this is a policy/config surface for a specific trust domain of PDMA1 queue-manager traffic. Study note: the near-1:1 naming match with `pdma1_core_ctx_axuser_regs.h` suggests a shared programming model across secure/context variants. Risk is confusing the secured/core-context and nonsecured/QM address spaces because names differ only in the middle qualifiers.
