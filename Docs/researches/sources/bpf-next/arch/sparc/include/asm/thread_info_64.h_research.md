# Research: sources/bpf-next/arch/sparc/include/asm/thread_info_64.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/thread_info_64.h`
Purpose: sparc64 low-level thread-info layout and flag packing. `struct thread_info` includes task/flags, saved FP/window state, `ksp`, fault info, buffered register windows, GSR/XFSR arrays, and full saved FP register area; the upper bytes of `flags` double as encoded per-thread status accessed via byte-pointer macros (`get_thread_wstate`, `get_thread_wsaved`, etc.). Integration is with trap return fast paths, scheduler, uaccess/fault handling, FP save, and compat mode; risk is especially high because flag bits and byte fields are intentionally packed for assembly-immediate tests.
