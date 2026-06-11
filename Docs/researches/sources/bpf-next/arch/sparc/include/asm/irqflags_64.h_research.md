# Research: sources/bpf-next/arch/sparc/include/asm/irqflags_64.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/irqflags_64.h`
- Purpose: sparc64 local interrupt flag API using `%pil`.
- Key symbols/config: inline save/restore/enable/disable helpers, disabled tests, and `arch_local_irq_save()` logic that preserves `PIL_NMI` while raising normal IRQ masking to `PIL_NORMAL_MAX`.
- Dependencies/integration: depends on `asm/pil.h`; this is the architecture backend for IRQ state management.
- Risks/study notes: comments explain an important invariant: only `0`, `PIL_NORMAL_MAX`, and `PIL_NMI` should be programmed. Code that writes arbitrary PIL values would violate these assumptions.
