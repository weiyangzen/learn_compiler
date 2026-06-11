# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme_qm_regs.h

Source group: `group-001009-d4d4c75db2eb`
Grouped report: `Docs/researches/groups/group-001009-d4d4c75db2eb_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme_qm_regs.h`
Offset map for the MME queue manager block. It defines the global registers at `0xD8000`, then producer queue base/index/push/status/rate-limit registers, completion queue control/status registers, CP message and LDMA/fence/debug registers, and PQ/CQ debug buffer access windows.

It pairs directly with `mme_qm_masks.h` to form the address+bitfield interface for the MME QMAN block. Integration role is low-level submission/completion hardware access for MME jobs. Risks: queue register programming is usually order-sensitive, but this file provides no sequencing clues; `PQ_PUSH*` fields imply multi-register doorbell semantics that must be coordinated correctly in calling code. Study note: the address layout is extremely close to `MME_CMDQ`, reinforcing that CMDQ is a specialized sibling or slice of this broader queue-management block.
