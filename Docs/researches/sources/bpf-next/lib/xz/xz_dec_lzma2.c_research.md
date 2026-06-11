# Research: sources/bpf-next/lib/xz/xz_dec_lzma2.c

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/xz/xz_dec_lzma2.c`
- Purpose: full LZMA2 decoder core, including dictionary management, range decoder, LZMA probability model, LZMA2 chunk framing, and optional MicroLZMA wrapper.
- Important symbols: `struct dictionary`, `struct rc_dec`, `struct lzma_dec`, `struct lzma2_dec`, `struct xz_dec_lzma2`; core functions `dict_*`, `rc_*`, `lzma_literal()`, `lzma_match()`, `lzma_rep_match()`, `lzma_main()`, `lzma_props()`, `lzma2_lzma()`, `xz_dec_lzma2_run()`, `xz_dec_lzma2_create()/reset()/end()`. MicroLZMA adds `xz_dec_microlzma_*`.
- Dependencies/config: depends on `xz_private.h` and `xz_lzma2.h`; mode macros (`DEC_IS_SINGLE/PREALLOC/DYNALLOC/MULTI`) significantly alter buffer ownership/allocation. `XZ_DEC_MICROLZMA` adds an alternate API and relaxed stream container rules.
- Integration role: actual decompressor engine used by `xz_dec_stream`, optionally wrapped by BCJ and optionally reused directly for raw/MicroLZMA decoding.
- Risks: heavy statefulness and tight invariants around dictionary pointers, range decoder normalization, chunk sizes, and partial input buffering. Many checks defend against corrupt input; mistakes here can become memory-safety bugs. Single-call mode reuses caller output buffer as workspace, which is subtle.
- Study notes: the most productive reading order is dictionary helpers -> range coder -> literal/match decode -> LZMA2 control state machine. `lzma2_lzma()` exists purely to satisfy the range decoder’s “need up to 21 bytes safely readable” assumption.
