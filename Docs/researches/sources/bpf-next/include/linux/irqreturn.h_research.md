# Research: sources/bpf-next/include/linux/irqreturn.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqreturn.h`
Purpose: defines the standard IRQ handler return type. Key symbols: `enum irqreturn` values `IRQ_NONE`, `IRQ_HANDLED`, `IRQ_WAKE_THREAD`, typedef `irqreturn_t`, and `IRQ_RETVAL(x)`. Dependencies: none. Risks/study notes: minimal but central to shared/threaded interrupt semantics.
