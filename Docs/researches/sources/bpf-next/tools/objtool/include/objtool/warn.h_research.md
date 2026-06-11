# Research: sources/bpf-next/tools/objtool/include/objtool/warn.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/include/objtool/warn.h`
- Purpose: warning/error/debug formatting helpers tied to objtool symbols/sections/instructions.
- Important symbols: `offstr()`, `WARN_*`, `ERROR_*`, `BT_INSN`, debug indentation macros, `dbg_checksum()`.
- Dependencies: libc, `objtool/builtin.h`, `objtool/elf.h`; uses global `opts`, `objname`, and disassembly helpers.
- Integration role: central diagnostics layer used across objtool sources, including backtrace/disassembly output.
- Risks/study notes: `offstr()` allocates; callers/macros free internally. `WARN_INSN` suppresses repeated warnings by setting `sym->warned`.
