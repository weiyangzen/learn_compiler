# Research: sources/bpftrace/src/ksyms.cpp

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/ksyms.cpp`
- Purpose: kernel symbol resolution backend with BCC fallback and optional BlazeSym support.
- Important symbols: `resolve_bcc()` uses `bcc_symcache`; `resolve_blazesym_impl()` symbolicates kernel addresses, optionally with inline frames and source info; `resolve()` switches backend based on `config_.use_blazesym`.
- Dependencies: `bcc_syms`, optional `blazesym`, `Config`, `SCOPE_EXIT`.
- Integration role: runtime stack/address pretty-printer for kernel symbols in textual/perf-style outputs.
- Risks: BlazeSym symbolizer is created once using `config_.show_debug_info`, while `resolve_blazesym_impl()` also accepts `show_debug_info`; per-call changes cannot fully override creation-time settings. Source-file formatting assumes `dir/file` concatenation is valid when both exist.
- Study notes: perf mode suppresses `@file:line` and prints inline frames differently; unresolved addresses fall back to pointer-string formatting.
