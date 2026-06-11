# Research: sources/bpf-next/arch/alpha/include/asm/rwonce.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/rwonce.h`
Purpose: Alpha-specific `READ_ONCE` strengthening for SMP. Key symbols: `__READ_ONCE(x)` adds `mb()`. Depends on `asm/barrier.h` and generic rwonce. Role: compensates for Alpha’s reordering of address-dependent loads. Risks/study: the comment is the key design note; Alpha needs stronger semantics than most architectures.
