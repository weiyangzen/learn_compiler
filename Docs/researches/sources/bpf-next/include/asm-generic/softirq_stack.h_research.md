# Research: sources/bpf-next/include/asm-generic/softirq_stack.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/softirq_stack.h`
- Purpose: dispatches softirq handling to an arch-provided dedicated stack or the generic inline path.
- Key symbols/config: `do_softirq_own_stack()`, no-op wrapper to `__do_softirq()` unless `CONFIG_SOFTIRQ_ON_OWN_STACK`.
- Dependencies/integration: used by interrupt/softirq entry code.
- Risks/study notes: stack-overflow resilience depends on enabling and implementing the own-stack path.
