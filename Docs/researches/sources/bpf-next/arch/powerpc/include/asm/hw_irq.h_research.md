# Research: sources/bpf-next/arch/powerpc/include/asm/hw_irq.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/hw_irq.h`
- Purpose: low-level interrupt enable/disable and soft-mask machinery for PowerPC, especially PPC64.
- Important symbols: PPC64 PACA flags `PACA_IRQ_*`, soft-mask states `IRQS_*`, hard enable/disable helpers `__hard_irq_enable()` / `__hard_irq_disable()`, PPC64 soft-mask accessors, `hard_irq_disable()`, lazy IRQ pending helpers, PMI pending helpers, `should_hard_irq_enable()`, `do_hard_irq_enable()`, `mtmsr_isync_irqsafe()`.
- Dependencies/integration: depends on MSR/SPR manipulation, PACA state, PMU policy (`power_pmu_wants_prompt_pmi()`), and trace IRQ flags. PPC32 falls back to raw MSR-based behavior.
- Risks/study notes: this header encodes subtle PPC64 soft-masking invariants. `irq_soft_mask_set()` warns if nonstandard masks omit `IRQS_DISABLED`, and `mtmsr_isync_irqsafe()` has special handling to avoid restoring `MSR_EE` incorrectly when soft-masked.
