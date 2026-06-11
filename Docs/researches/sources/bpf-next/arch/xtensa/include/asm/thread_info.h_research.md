# Research: sources/bpf-next/arch/xtensa/include/asm/thread_info.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/thread_info.h`
Purpose: low-level per-thread state layout. Key symbols: `struct thread_info`, coprocessor save areas, `current_thread_info()`, `TIF_*` flags, `THREAD_SIZE`. Integration role: entry assembly, scheduling, preemption, syscall work, and coprocessor ownership all depend on exact field offsets. Risks/study notes: comments explicitly require assembly offset sync; `current_thread_info()` derives from stack masking.
