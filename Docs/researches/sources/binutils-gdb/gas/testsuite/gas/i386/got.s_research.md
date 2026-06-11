# Research: sources/binutils-gdb/gas/testsuite/gas/i386/got.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/got.s`
- Purpose: relocation-syntax coverage for `@GOT` expressions in instructions and memory operands, in both AT&T and Intel syntax.
- Important symbols/config: `_start`; immediate, memory, arithmetic, call/jump indirect, `lsll`, `bndcn`, `movlps`, and Intel `offset foo@got`.
- Dependencies/integration: exercises relocation parsing, operand-class restrictions, and how GOT relocations interact with instruction encodings.
- Risks/study notes: useful for ABI/tooling study because reloc syntax affects object semantics, not just parsing. No expected relocation records are shown here.
