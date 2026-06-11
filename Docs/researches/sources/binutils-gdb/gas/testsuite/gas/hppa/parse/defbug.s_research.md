# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/defbug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/defbug.s`
- Purpose: Stress case for dense one-line directive/instruction parsing with `!` separators and labels.
- Important symbols/configuration: Packs `.export`, `.label`, `.proc`, `.callinfo`, `.entry`, branches, and instructions into a compressed stream; references imported `_seterrno`.
- Dependencies/integration: Targets the lexer/scrubber more than the backend encoder.
- Risks/study notes: High risk of tokenization bugs due to inline separators, comments, and label placement.
