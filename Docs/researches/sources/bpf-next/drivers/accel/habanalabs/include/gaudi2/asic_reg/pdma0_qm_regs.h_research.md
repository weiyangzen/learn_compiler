# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_regs.h

Source group: `group-001005-ade6925e20c1`
Grouped report: `Docs/researches/groups/group-001005-ade6925e20c1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_regs.h`
- Auto-generated register address map for the `PDMA0_QM` hardware block, exposing absolute MMIO offsets as `mmPDMA0_QM_*` macros.
- The layout shows the block structure clearly: global config/error registers first, then indexed producer/completion queues, CP message/fence state, PQC, arbitration tables, ARC CQ support, AXUSER-related message bases/CIs, and tail-end debug/perf/rate-limit registers.
- It integrates with `pdma0_qm_masks.h`: driver code needs both the address macro and the corresponding field masks. Study note: the repeated numbered registers reveal hardware multiplicity (four PQs, five CQs, many arbitration slots). Risk is mostly address-selection mistakes across similarly named indexed macros.
