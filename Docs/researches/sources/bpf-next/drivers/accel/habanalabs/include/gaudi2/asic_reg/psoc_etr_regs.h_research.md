# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_etr_regs.h

Source group: `group-001005-ade6925e20c1`
Grouped report: `Docs/researches/groups/group-001005-ade6925e20c1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_etr_regs.h`
- Auto-generated MMIO address definitions for the `PSOC_ETR` trace block.
- The addresses expose a conventional ETR register layout: buffer sizing/status/pointers first, AXI and formatter controls next, then integration-test and identification/claim/lock registers near the end of the region.
- Integration is with `psoc_etr_masks.h`; together they define the full trace-buffer control surface for PSOC firmware or driver bring-up/debug. Study note: the identification register run at the end is useful for recognizing standard IP layout versus Habana-specific control registers.
