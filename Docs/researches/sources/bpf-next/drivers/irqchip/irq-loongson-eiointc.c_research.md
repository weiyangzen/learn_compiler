# Research: sources/bpf-next/drivers/irqchip/irq-loongson-eiointc.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-loongson-eiointc.c`
- Purpose: Loongson extended I/O interrupt controller with node-aware routing, CPU affinity programming, ACPI/OF init, and cascade into PCH PIC/MSI domains.
- Important symbols: `eiointc_priv`, routing helpers `eiointc_set_irq_route()` / `veiointc_set_irq_route()`, `eiointc_router_init()`, `eiointc_irq_dispatch()`, domain ops, and ACPI discovery/registration helpers.
- Dependencies/integration: LoongArch IOCSR/CSR access, cpuhotplug, syscore resume, MADT parsing for EIO/BIO/MSI PICs, and optional virtualization feature detection for encoded CPU routing.
- Risks/study notes: topology assumptions are everywhere: nodes, cores per node, flatmode vs non-flatmode, and virtual-extension capabilities all affect register programming. This is the main routing fabric for external interrupts on Loongson, so study `route_info`, ISR bank handling, and ACPI cascade setup together rather than in isolation.
