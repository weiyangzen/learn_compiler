# Research: sources/bpf-next/arch/xtensa/include/asm/processor.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/processor.h`
Purpose: CPU/ABI process model header. Key symbols: `TASK_SIZE`, fake exception causes, interrupt level helpers, `thread_struct`, `USER_PS_VALUE`, `start_thread`, return-address conversion macros, special-register accessors. Dependencies: variant/core config, ptrace/register layouts, ABI selection (`WINDOWED` vs `CALL0`). Integration role: thread creation, exception setup, context switching, and low-level register access all share these definitions. Risks/study notes: windowed-ABI address reconstruction and `start_thread` state initialization are correctness-critical for exec/signal/ptrace.
