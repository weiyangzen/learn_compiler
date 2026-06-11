# Research: sources/bpf-next/drivers/mfd/db8500-prcmu-regs.h

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/db8500-prcmu-regs.h`
- Purpose: register-offset and bitfield header for the DB8500 PRCMU MMIO block.
- Important symbols/config: defines mailbox/TCDM register layout, PLL and clock-management fields, wakeup bits, reset controls, DSI PLL controls, and helper macro `BITS(_start, _end)`.
- Dependencies/integration: consumed heavily by `db8500-prcmu.c` for low-level MMIO, mailbox protocol, and clock-rate calculations.
- Risks: contains duplicated macro names like `PRCM_PLLDSI_LOCKP` and `PRCM_APE_SOFTRST`, which can hide edits and make review error-prone.
- Study notes: many macros are offsets while others are absolute `prcmu_base + offset` expressions; code using them must know which style it is touching.
