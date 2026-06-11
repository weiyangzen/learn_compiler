# Research: sources/bpf-next/drivers/misc/sgi-gru/grukdump.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/grukdump.c`
- Purpose: user-requested dumping of GRU chiplet state, including TFMs, TGHs, CCHs, CBs, TFHs, CBEs, and optional data-segment contents.
- Important symbols: `gru_dump_chiplet_request()`, `gru_dump_tfm()`, `gru_dump_tgh()`, `gru_dump_context()`, `gru_dump_context_data()`, `gru_user_copy_handle()`.
- Dependencies: GRU handle/table helpers, userspace copy APIs, `array_index_nospec()` for bounded gid selection.
- Integration role: diagnostic/introspection path layered on top of live GRU mapped state.
- Risks: dump correctness depends on optional CCH locking and optional CBR cache flushing. Buffer sizing is checked incrementally, but callers must provide enough space for variable-size dumps. Live-state races are only partially mitigated.
- Study notes: `lock_cch` and `flush_cbrs` in the request materially affect fidelity. Header fields capture owner PID, VMA base, counts, and whether the CCH was successfully locked.
