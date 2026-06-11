# Research: sources/bpf-next/arch/arm/mach-pxa/irq.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/irq.c`
Purpose: core PXA interrupt-controller implementation for both legacy board files and DT-based boot. Key symbols/config: register offsets `ICIP/ICMR/...`, mask/unmask helpers, handlers `icip_handle_irq()` and `ichp_handle_irq()`, IRQ-domain setup, suspend/resume save state, and DT entry `pxa_dt_irq_init()`. Dependencies/integration: uses `io_p2v(0x40d00000)` for legacy mapping, `irq_domain_create_legacy()`, and family-specific wake callbacks supplied by SoC code. Risks/study notes: `pxa_init_irq_common()` is called with `node == NULL` from legacy `pxa_init_irq()`, so understanding how `irq_domain_create_legacy(of_fwnode_handle(node), ...)` behaves in that case matters; save/restore of IPR is conditional on CPUs with priority registers.
