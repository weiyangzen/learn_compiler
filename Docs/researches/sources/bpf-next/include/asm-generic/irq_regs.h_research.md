# Research: sources/bpf-next/include/asm-generic/irq_regs.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/irq_regs.h`
- Purpose: per-CPU storage for the current interrupt-frame register pointer.
- Key symbols: `DECLARE_PER_CPU(struct pt_regs *, __irq_regs)`, `get_irq_regs()`, `set_irq_regs()`.
- Dependencies/integration: relies on per-CPU accessors; used by tracing, oops, and interrupt-context consumers.
- Risks/study notes: callers must preserve nesting discipline; `set_irq_regs()` returns the old pointer for that reason.
