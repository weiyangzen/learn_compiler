# Research: sources/bpf-next/tools/objtool/include/objtool/objtool.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/include/objtool/objtool.h`
- Purpose: top-level objtool file/session state and public command entrypoints.
- Important symbols: `struct objtool_file` wraps the loaded ELF plus instruction hash/lists and options-derived flags; `struct pv_state` tracks paravirt targets.
- Dependencies: kernel hash/list helpers, `objtool/elf.h`.
- Integration role: shared state object passed into check/ORC/paravirt code; `objtool_open_read()` and `objtool_pv_add()` are declared here.
- Risks/study notes: `objtool_file` mixes persistent object data with one-run analysis lists, so reuse across multiple inputs is intentionally blocked in `objtool.c`.
