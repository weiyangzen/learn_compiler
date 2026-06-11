# Research: sources/bpf-next/drivers/irqchip/irq-sifive-plic.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-sifive-plic.c`
Purpose: full RISC-V PLIC driver with DT and ACPI support, per-hart enable state, suspend/resume, and vendor quirks. Important symbols include `struct plic_priv`, per-CPU `struct plic_handler`, enable toggling helpers, `plic_handle_irq`, domain translate/alloc ops, and quirk paths for edge-capable variants and the CP100 claim-register erratum. Dependencies span OF/ACPI IRQ descriptions, CPU hotplug, syscore suspend, and the parent RISC-V local interrupt controller for `RV_IRQ_EXT`. Integration role: `plic_probe()` maps registers, discovers interrupt count and contexts, binds contexts to CPUs, creates a linear irqdomain, and installs either a normal or erratum-aware chained handler on the parent external interrupt. Risks/study notes: hardware interrupt 0 is reserved and many loops explicitly skip it; affinity changes rewrite enable bits across hart contexts; CP100 path temporarily rewrites enable masks to isolate a single pending interrupt, so register cache correctness is critical.
