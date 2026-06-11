# Research: sources/bpf-next/drivers/irqchip/irq-aclint-sswi.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/irq-aclint-sswi.c`
- Purpose: RISC-V ACLINT software-interrupt controller driver providing Linux IPI delivery over per-hart SSWI registers.
- Important symbols: per-CPU `sswi_cpu_regs`, `aclint_sswi_ipi_send()`, `aclint_sswi_ipi_handle()`, `aclint_sswi_parse_irq()`, `aclint_sswi_probe()`, and T-HEAD-specific gating.
- Dependencies/integration: hooks into RISC-V INTC domains, `ipi_mux`, CPU hotplug states, OF IRQ/hart parsing, and vendor CSR checks for T-HEAD.
- Behavior notes: one shared `sswi_ipi_virq` is created once; multiple SSWI nodes may contribute per-CPU register mappings without re-registering the IRQ; incoming SSWI clears the pending bit then hands off to muxed IPIs.
- Risks/study notes: correctness depends on hart-index and hartid parsing matching CPU topology; controller only supports `RV_IRQ_SOFT` parents and rejects mismatches.
