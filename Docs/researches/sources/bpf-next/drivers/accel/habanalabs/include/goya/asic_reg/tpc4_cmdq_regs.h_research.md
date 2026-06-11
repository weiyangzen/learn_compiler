# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_cmdq_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_cmdq_regs.h`
Register map for `TPC4_CMDQ` (`Prototype: CMDQ`), focused on command queue global control, completion queue management, CP message bases, LDMA offsets, fences, status, and CQ buffer inspection. It depends on external MMIO helpers and likely pairs with async-event handling for command queue faults/completions. Risks/study notes: unlike `QM`, there is no producer queue block here; the split between CMDQ and QM headers is important for understanding which engine owns submission versus completion state.
