# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma1_core_ctx_axuser_regs.h

Source group: `group-001005-ade6925e20c1`
Grouped report: `Docs/researches/groups/group-001005-ade6925e20c1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma1_core_ctx_axuser_regs.h`
- Auto-generated address definitions for the `PDMA1_CORE_CTX_AXUSER` block, which appears dedicated to AXI user/context metadata programming for a PDMA1 core context.
- Key symbols cover host-bus AXUSER components such as `HB_ASID`, MMU bypass, ordering/no-snoop, QoS, emem/core selectors, end-to-end coordination, read/write override low/high words, and LB coordination/lock/override.
- Integration role is narrow but important: this header gives the MMIO endpoints for per-context AXUSER policy setup. With no mask companion shown here, consumers likely treat these as whole-register writes. Main risk is writing security/context-routing knobs incorrectly, especially because a similarly named nonsecured QM block exists nearby.
