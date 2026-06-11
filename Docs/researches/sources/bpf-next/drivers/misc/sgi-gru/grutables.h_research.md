# Research: sources/bpf-next/drivers/misc/sgi-gru/grutables.h

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/grutables.h`
- Purpose: central internal header defining GRU driver global state, per-mm/per-vma/per-thread/per-chiplet/per-blade tables, stats, macros, lock helpers, and cross-file function prototypes.
- Important symbols/config: `struct gru_stats_s`, `struct gru_mm_struct`, `struct gru_vma_data`, `struct gru_thread_state`, `struct gru_state`, `struct gru_blade_state`, stats/debug macros `STAT()` and `gru_dbg()`, ASID macros `GRUASID`, iteration macros like `for_each_gru_on_blade`, handle lock helpers, and `is_kernel_context()`.
- Dependencies: includes kernel MMU/wait/mutex/refcount types plus GRU architectural headers `gru.h`, `grulib.h`, `gruhandles.h`.
- Integration role: shared internal contract across the GRU driver; nearly every GRU source file depends on these structures and macros.
- Risks: structure layout is large and performance-sensitive; comments indicate some fields are protected by different locks, so misuse can silently corrupt shared state; `gru_thread_state.ts_gdata[]` is a flexible tail buffer whose sizing must stay aligned with `gru_alloc_gts()`.
- Study notes: this header is the best map of driver architecture and locking domains; the comments around table relationships explain the intended object graph better than the code paths do.
