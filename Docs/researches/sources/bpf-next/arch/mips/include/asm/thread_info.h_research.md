# Research: sources/bpf-next/arch/mips/include/asm/thread_info.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/thread_info.h`
- Defines the low-level per-thread structure shared with the kernel stack and exception entry code, along with thread flag bits and stack-size geometry.
- Important symbols: `struct thread_info`, `INIT_THREAD_INFO`, `$28`-backed `current_thread_info()`, `THREAD_SIZE/THREAD_MASK`, `TIF_*` and `_TIF_*` flags, syscall/work masks, and CP0 CPU-ID extraction constants for SMP entry.
- Risks/study notes: comments explicitly warn that assembly constants must track struct layout; the `$28/$gp` register contract is fundamental to MIPS kernel entry, VDSO exclusions, and fast current lookup.
