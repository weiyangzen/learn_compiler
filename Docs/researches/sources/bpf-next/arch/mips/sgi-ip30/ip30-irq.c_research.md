# Research: sources/bpf-next/arch/mips/sgi-ip30/ip30-irq.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-irq.c`
- Purpose: HEART interrupt-controller implementation, including normal interrupt dispatch, fatal/error interrupt reporting, IRQ domain management, and affinity.
- Key symbols: `struct heart_irq_data`, `heart_irq_map`, per-CPU `irq_enable_mask`, `ip30_normal_irq()`, `ip30_error_irq()`, heart irq_chip methods, domain ops, `ip30_install_ipi()`, `arch_init_irq()`.
- Dependencies/integration: installs chained handlers on the HEART L0/L1/L2/error CPU lines, reserves hardware/software-specific interrupt bits, and uses the default Linux IRQ domain for device interrupts.
- Risks/study notes: `heart_domain_alloc()` allocates `struct heart_irq_data` but does not initialize `hd->cpu` or `hd->irq_mask`; the chip callbacks dereference both, so default-started IRQs would need careful tracing. Error IRQs panic after logging `HEART` state.
