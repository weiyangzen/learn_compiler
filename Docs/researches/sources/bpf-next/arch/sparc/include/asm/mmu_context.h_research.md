# Research: sources/bpf-next/arch/sparc/include/asm/mmu_context.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/mmu_context.h`
- Purpose: width-dispatch wrapper for MMU context lifecycle/switch helpers.
- Key symbols/config: selects `mmu_context_32.h` or `_64.h`.
- Dependencies/integration: included by scheduler/MM code.
- Risks/study notes: semantics differ substantially by width.
