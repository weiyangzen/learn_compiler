# Research: sources/bpf-next/arch/openrisc/kernel/irq.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/irq.c`
- Purpose: basic interrupt flag save/restore and IRQ domain initialization.
- Important symbols: `arch_local_save_flags`, `arch_local_irq_restore`, `init_IRQ`.
- Dependencies/integration: uses `mfspr/mtspr(SPR_SR)` and generic `irqchip_init`.
- Risks/study notes: only manipulates `IEE|TEE` bits; callers expecting full SR restoration need to know that.
