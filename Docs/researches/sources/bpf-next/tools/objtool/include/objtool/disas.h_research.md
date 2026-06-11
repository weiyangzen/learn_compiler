# Research: sources/bpf-next/tools/objtool/include/objtool/disas.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/include/objtool/disas.h`
- Purpose: disassembly abstraction with compile-time opt-in via `DISAS`.
- Important symbols: context lifecycle (`disas_context_create/destroy`), instruction rendering (`disas_insn`, `disas_result`, `disas_print_*`), and alternative naming helpers.
- Dependencies: when `DISAS` is off, includes `objtool/warn.h` and returns stubs, with a rebuild warning on context creation.
- Integration role: lets tracing/warnings print symbolic instruction context without hard-linking libopcodes in minimal builds.
- Risks/study notes: callers must tolerate `NULL`/`-1` stubs when disassembly support is absent.
