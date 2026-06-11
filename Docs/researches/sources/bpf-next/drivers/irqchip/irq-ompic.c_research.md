# Research: sources/bpf-next/drivers/irqchip/irq-ompic.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-ompic.c`
- Purpose: OpenRISC multi-core IPI controller using shared memory-mapped control/status registers.
- Important symbols: register macros `OMPIC_CTRL/STAT`, `ompic_raise_softirq()`, `ompic_ipi_handler()`, `ompic_of_init()`, per-CPU `ops` bitmap.
- Dependencies/integration: OF-only, requests a percpu IRQ, installs SMP cross-call hook with `set_smp_cross_call()`, and relies on atomic `set_bit`/`xchg` ordering guarantees for message delivery.
- Risks: only one OMPIC instance supported; handler ignores status register contents beyond issuing ACK and drains only software-maintained pending bits; correctness depends on architecture-specific memory-barrier behavior documented in comments.
- Study notes: the hardware just provides a level interrupt nudge plus source/destination metadata; Linux uses its own per-CPU bitmap as the real queued IPI state.
