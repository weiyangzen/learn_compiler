# Research: sources/bpf-next/include/linux/irq_work_types.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irq_work_types.h`
Purpose: shared type definition for irq-work objects. Key symbols: `struct irq_work` with `__call_single_node`, callback pointer, and `rcuwait irqwait`. Dependencies: SMP types and generic scalar types. Risks/study notes: extremely small but foundational; queue/state semantics live in other headers and implementation, so this file mainly matters for embedding and ABI layout within kernel code.
