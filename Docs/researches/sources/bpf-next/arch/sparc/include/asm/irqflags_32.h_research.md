# Research: sources/bpf-next/arch/sparc/include/asm/irqflags_32.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/irqflags_32.h`
- Purpose: 32-bit local interrupt flag API built around `%psr`.
- Key symbols/config: declarations for `arch_local_irq_restore/save/enable`, inline `arch_local_save_flags()`, `arch_local_irq_disable()`, and disabled-state tests using `PSR_PIL`.
- Dependencies/integration: depends on `asm/psr.h`; forms the backend of `local_irq_*()` on sparc32.
- Risks/study notes: `arch_local_irq_disable()` delegates to `arch_local_irq_save()` and discards the saved value, so callers must use the proper save/restore API when state matters.
