# Research: sources/bpf-next/arch/sh/include/asm/thread_info.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/thread_info.h`
- Purpose/key symbols: Low-level per-thread state layout and flags. Defines fault-code bits, `thread_info`, stack sizing, `current_thread_info()`, TIF flag assignments/masks, and thread-synchronous FPU-use status.
- Dependencies/integration/risks: Central to entry, scheduling, syscall return work, and fault handling; depends on `THREAD_SIZE` alignment and optional banked-register access. Risks are strong binary coupling to assembly (`entry-common.S`) and packed flag-bit budget constraints.
