# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_masks.h

Source group: `group-001005-ade6925e20c1`
Grouped report: `Docs/researches/groups/group-001005-ade6925e20c1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_masks.h`
- Auto-generated bitfield catalog for the `PDMA0_QM` block; it defines `*_SHIFT`/`*_MASK` macros for programming and decoding queue-manager registers rather than any executable logic.
- Important groups are global enable/stop/error control (`GLBL_CFG*`, `GLBL_ERR_*`, `GLBL_STS*`), per-queue state for PQ/CQ/CP, command-processor fence/barrier state, arbitration (`ARB_*`), ARC-facing CQ/AXI override controls, address/range overrides, rate limiting, and performance counters.
- Its direct dependency is the companion address map in `pdma0_qm_regs.h`; integration is via low-level MMIO helpers that combine `mmPDMA0_*` register addresses with these masks. Main risks are silent misuse from raw macros, many near-duplicate fields (`*_4`, queue-indexed variants), reserved bits that must stay untouched, and the “do not edit” nature implying changes must come from the generator/source spec.
