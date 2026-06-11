# Research: sources/bpf-next/arch/arm/kernel/entry-v7m.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/entry-v7m.S`
Purpose: ARMv7-M specific exception entry, IRQ, PendSV, context switch, and vector table. Important symbols/config: `v7m_exception_entry`, `__irq_entry`, `__pendsv_entry`, `__switch_to`, `vector_table`, and `exc_ret`. Dependencies/integration: relies on `entry-header.S`’s v7M helpers and Cortex-M SCB register definitions. Risks/study: explicitly does not support `CONFIG_TRACE_IRQFLAGS`; exception-frame format and PSP/MSP handling are the core study points.
