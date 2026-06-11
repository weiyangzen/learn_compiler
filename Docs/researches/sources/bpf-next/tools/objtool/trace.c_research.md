# Research: sources/bpf-next/tools/objtool/trace.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/trace.c`
- Purpose: implementation backing trace macros for CFI state and alternative traversal.
- Important symbols: global `trace`/`trace_depth`, `cfi_reg_name()`, `trace_insn_state()`, `trace_alt_begin()`, `trace_alt_end()`.
- Dependencies: `objtool/trace.h`, arch register-name table, disassembly output helpers.
- Integration role: renders high-signal state deltas instead of full state dumps, and shows alternative-entry/exit structure during analysis debugging.
- Risks/study notes: `cfi_reg_name()` uses a shared static buffer for synthetic names; callers that need stability must copy, as `trace_cfi_reg()` does via `strdup()`.
