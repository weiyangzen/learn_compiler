# Research: sources/bpf-next/drivers/irqchip/irq-loongarch-avec.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-loongarch-avec.c`
- Purpose: LoongArch AVEC interrupt/MSI controller that allocates per-CPU interrupt vectors and composes MSI target addresses accordingly.
- Important symbols: global `loongarch_avec`, `irq_map` per CPU/vector, `avecintc_data` migration state, `avecintc_alloc_vector()`, `avecintc_set_affinity()`, `avecintc_irq_dispatch()`, and the irq-matrix allocator.
- Dependencies/integration: parent cascade on `INT_AVEC`, LoongArch CSR/IOCSR access, cpuhotplug, irq-matrix, and MSI-lib domain selection. ACPI parsing provides the base MSI message address.
- Risks/study notes: SMP vector migration is the hard part here; pending-list synchronization and delayed freeing of old vectors are correctness-critical. Study the vector lifecycle first, then the MSI address composition, since Linux IRQ numbers are not the same thing as AVEC vectors in this driver.
