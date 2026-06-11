# Research: sources/bpf-next/drivers/irqchip/alphascale_asm9260-icoll.h

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/alphascale_asm9260-icoll.h`
- Purpose: register and bitfield header for the ASM9260 interrupt collector.
- Important symbols: register offsets like `ASM9260_HW_ICOLL_VECTOR`, `LEVELACK`, `CTRL`, `INTERRUPTn`, `VBASE`, and bit helpers such as `ASM9260_BM_CTRL_ARM_RSE_MODE`, `ASM9260_BM_INT_ENABLE`.
- Dependencies/integration: ABI/tooling-relevant hardware contract for any ASM9260 icoll driver; this file alone does not implement behavior.
- Study notes: comments are detailed and explain unusual register aliasing modes (`set/clr/toggle`) and interrupt in-service semantics.
