# Research: sources/bpf-next/drivers/irqchip/irq-econet-en751221.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-econet-en751221.c`
- Purpose: EcoNet EN751221 interrupt controller with special support for per-CPU interrupts via “shadow” IRQ numbers that mask VPE1 independently.
- Important symbols: fixed `IRQ_COUNT = 40`, `interrupt_shadows[]` encoding `NOT_PERCPU`/`IS_SHADOW`/shadow index, and MMIO registers for mask/pending on two 32-bit banks.
- Core flow: parent chained handler reads both pending registers and dispatches all set bits via `econet_intc_handle_pending()`. Child chip mask/unmask routes through `econet_chmask()`, which redirects VPE1 operations to the configured shadow IRQ.
- DT/config: `econet,shadow-interrupts` is parsed as `<target shadow>` pairs and validated for range/conflicts. Shadow IRQs themselves are not mappable into Linux.
- Mapping policy: non-per-CPU lines use `handle_level_irq`; lines with shadows are mapped as `handle_percpu_devid_irq` and marked percpu devid.
- Risks/study notes: comments assume a 2-VPE system and that `smp_processor_id()` never exceeds 1; shadow semantics are critical and only enforced by DT validation; writes are done under a raw spinlock with IRQs expected disabled by callers.
