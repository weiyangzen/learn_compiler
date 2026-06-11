# Research: sources/bpf-next/drivers/irqchip/irq-loongarch-cpu.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-loongarch-cpu.c`
- Purpose: primary LoongArch CPU interrupt controller domain, plus ACPI cascade wiring into liointc/eiointc/avec and PCH subdomains.
- Important symbols: global `irq_domain`, `cpuintc_handle`, `cpu_irq_controller`, `handle_cpu_irq()`, and ACPI helpers `lpic_get_gsi_domain_id()` / `lpic_gsi_to_irq()`.
- Dependencies/integration: OF or ACPI init, CSR ECFG/ESTAT masking, and downstream initialization of Loongson-specific external interrupt controllers.
- Risks/study notes: GSI routing depends on several external domain-handle globals (`liointc_handle`, `pch_lpc_handle`, `pch_pic_handle[]`), so this file is central integration glue rather than a self-contained irqchip. CPU IRQs are mapped as percpu IRQs only.
