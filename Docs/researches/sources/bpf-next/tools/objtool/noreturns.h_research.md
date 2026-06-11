# Research: sources/bpf-next/tools/objtool/noreturns.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/noreturns.h`
- Purpose: sorted manifest of kernel functions objtool must treat as non-returning.
- Important symbols: repeated `NORETURN(name)` entries.
- Dependencies: consumer defines `NORETURN`.
- Integration role: supplements CFG reconstruction where ELF/debug metadata alone is insufficient.
- Risks/study notes: list staleness directly affects unreachable-path analysis; sortedness is documented and likely assumed for maintenance.
