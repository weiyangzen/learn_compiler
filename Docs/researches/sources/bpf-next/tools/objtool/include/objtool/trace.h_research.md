# Research: sources/bpf-next/tools/objtool/include/objtool/trace.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/include/objtool/trace.h`
- Purpose: trace-printing macros for instruction/alternative/state debugging, enabled only with `DISAS`.
- Important symbols: `TRACE_*` macro family, global `trace`/`trace_depth`, `trace_insn_state()`, `trace_alt_begin/end()`.
- Dependencies: `objtool/check.h`, `objtool/disas.h`; falls back to empty macros when `DISAS` is off.
- Integration role: lightweight instrumentation layer around analysis walks without forcing runtime checks at every call site.
- Risks/study notes: some macros mutate `insn->trace`; depth accounting must stay balanced across alternative-entry/exit paths.
