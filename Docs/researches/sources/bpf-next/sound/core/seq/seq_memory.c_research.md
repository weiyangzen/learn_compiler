# Research: sources/bpf-next/sound/core/seq/seq_memory.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_memory.c`
- Purpose: sequencer event-cell pool manager plus helpers for variable-length event payloads (`SNDRV_SEQ_EVENT_LENGTH_VARIABLE`), including dump/expand, cell allocation, duplication, and pool lifecycle.
- Important symbols: `snd_seq_dump_var_event()`, `snd_seq_expand_var_event()`, `snd_seq_expand_var_event_at()`, `snd_seq_event_dup()`, `snd_seq_cell_free()`, `snd_seq_pool_init()/done()/new()/delete()`, internal `dump_var_event()` and `snd_seq_cell_alloc()`.
- Dependencies: `sound/seq_kernel.h` event layout/macros, Linux user-copy helpers, wait queues, spinlocks, atomics, and queue code that stores variable payloads as chained `snd_seq_event_cell`s.
- Integration role: sits on the hot path for queued SysEx/other variable events; converts between user pointer, kernel pointer, and chained-cell storage formats, and provides backpressure via pool watermarks and `output_sleep`.
- Risks/study notes: payload storage has three modes documented in-file and is central to understanding sequencer buffering; `snd_seq_expand_var_event_at()` computes a truncated `len` but calls `expand_var_event(..., count, ...)`, which looks harmless for chained/kernel-backed payloads but is a visible overread risk on the `SNDRV_SEQ_EXT_USRPTR` path; pool teardown busy-waits until `counter` reaches zero.
