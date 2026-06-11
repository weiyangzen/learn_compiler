# Research: sources/bpf-next/arch/nios2/include/asm/thread_info.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/thread_info.h`
Purpose: low-level per-thread metadata and flag bits. Important items are `THREAD_SIZE`, `struct thread_info`, `current_thread_info()`, `TIF_*` and `_TIF_*`, and `_TIF_WORK_MASK`; it is consumed heavily by entry assembly and scheduler code. Risk/study note: comment explicitly says assembly constants must be updated if `thread_info` layout changes.
