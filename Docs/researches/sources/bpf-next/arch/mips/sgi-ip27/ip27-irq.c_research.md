# Research: sources/bpf-next/arch/mips/sgi-ip27/ip27-irq.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-irq.c`
- Purpose: Hub interrupt-domain implementation for IP27, including affinity routing and chained handlers for the two Hub pending registers.
- Key symbols: `struct hub_irq_data`, `hub_irq_map`, per-CPU `irq_enable_mask`, `alloc_level()`, `enable_hub_irq()`, `set_affinity_hub_irq()`, domain ops, `ip27_do_irq_mask0/1()`, `install_ipi()`, `arch_init_irq()`.
- Dependencies/integration: creates the default IRQ domain, maps Hub pending lines onto Linux IRQs, handles scheduler/call-function IPIs specially, and writes remote Hub mask registers for affinity.
- Risks/study notes: `hub_domain_free()` frees `chip_data` but does not visibly clear the allocated bit in `hub_irq_map`, so hwirq levels may leak across free/realloc cycles. Both pending handlers service a single source per invocation.
