# Research: sources/bpf-next/arch/alpha/include/asm/processor.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/processor.h`
Purpose: process address-space constants and a few CPU/thread helpers. Key symbols: `TASK_SIZE`, `STACK_TOP`, `TASK_UNMAPPED_BASE`, `start_thread()`, `KSTK_EIP`, `KSTK_ESP`, `prefetch/prefetchw`. Depends on ptrace/thread-info conventions. Role: provides core arch process model constants. Risks/study: user VA is fixed at 42 bits in this header.
