# Research: sources/bpf-next/arch/m68k/include/asm/thread_info.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/thread_info.h`
Purpose: thread-info layout, stack sizing, and TIF flag definitions. Key symbols: `THREAD_SIZE[_ORDER]`, `struct thread_info`, `current_thread_info()`, `TIF_*` and `_TIF_*`. Integration/risk/study: entry assembly depends on exact bit positions and stack alignment rules noted in comments.
