# Research: sources/bpf-next/arch/sparc/include/asm/thread_info_32.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/thread_info_32.h`
Purpose: sparc32 low-level thread state layout, assembly offsets, and thread flag definitions. `struct thread_info` stores window masks, CPU/preempt/IRQ counts, saved kernel switch state, buffered register windows, and `w_saved`; macros define `THREAD_SIZE`, `current_thread_info()` via `%g6`, TI_* offsets, and task flags like `TIF_USEDFPU`. Integration is with virtually all assembly/trap/switch code; risk is very high because assembly offsets must exactly track struct layout.
