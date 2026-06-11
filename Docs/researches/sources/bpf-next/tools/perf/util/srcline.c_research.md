# Research: sources/bpf-next/tools/perf/util/srcline.c

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/srcline.c`
- Purpose: resolves instruction addresses to `file:line` strings and inline frame lists, with backend fallback and per-DSO failure throttling.
- Important symbols/config: `srcline_full_filename`, `srcline__unknown`, `A2L_FAIL_LIMIT`; helpers include `srcline_from_fileline()`, `new_inline_sym()`, backend dispatcher `addr2line()`, public `get_srcline()`, `get_srcline_split()`, and RB-tree caches for srclines/inlines.
- Dependencies/integration: depends on DSO/symbol abstractions plus multiple optional backends (`libdw`, LLVM, libbfd, external `addr2line`). `__get_srcline()` is consumed by sort/annotation code; inline-node functions support callchain or annotation views.
- Risks/study notes: failure accounting mutates DSO state and can permanently disable srcline lookup after repeated misses. Ownership is subtle: some strings are heap-owned, `SRCLINE_UNKNOWN` is a shared sentinel, and inline symbols may alias the real symbol or a synthetic one depending on `new_inline_sym()`.
