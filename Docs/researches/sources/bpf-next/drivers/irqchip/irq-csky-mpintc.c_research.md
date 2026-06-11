# Research: sources/bpf-next/drivers/irqchip/irq-csky-mpintc.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-csky-mpintc.c`
- Purpose: multi-processor C-SKY interrupt controller with local per-CPU interrupt blocks, shared global routing registers, trigger configuration, and SMP IPI support.
- Important symbols: `INTCG_base`, per-CPU `intcl_reg`, `__trigger[]` trigger cache, fixed `IPI_IRQ = 15`, `COMM_IRQ_BASE = 32`.
- Core flow: root handler dispatches the IRQ number currently reported in `INTCL_RDYIR`. Mask/unmask/eoi operate on the current CPU’s local block; unmask also writes cached trigger mode into either local or global config space via `setup_trigger()`.
- Trigger/affinity: `csky_mpintc_set_type()` stores one of four 2-bit trigger encodings. For shared IRQs (`>= COMM_IRQ_BASE`), `csky_irq_set_affinity()` writes a CPU route or broadcast route into `INTCG_CIDSTR`.
- Domain mapping: local IRQs become per-CPU devid IRQs; shared IRQs use `handle_fasteoi_irq`. Translation accepts 1-cell or 2-cell specs, defaulting missing type to level-high.
- SMP integration: `csky_mpintc_send_ipi()` writes mailbox-style signal values; init creates a Linux mapping for `IPI_IRQ` and hands it to `set_send_ipi()`.
- Risks/study notes: `irq_data_update_effective_affinity()` is given `cpumask_of(cpu)` after bit 31 may be ORed into `cpu`, which deserves scrutiny; driver maps controller base from a CPU control register rather than DT `reg`.
