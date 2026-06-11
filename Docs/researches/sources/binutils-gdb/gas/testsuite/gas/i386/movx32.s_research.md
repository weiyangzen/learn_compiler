# Research: sources/binutils-gdb/gas/testsuite/gas/i386/movx32.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/movx32.s`
Purpose: exhaustive 32-bit matrix of `movsx`/`movzx` aliases with intentionally varied source/destination sizes. Important symbols/config: labels `movsx` and `movzx`, aliases like `movsxb`, `movsbw`, `movswl`, `movzxb`, `movzbw`, `movzwl`; integration role: parser/semantic coverage for suffix aliases and invalid width combinations; risks/study notes: because many combinations are nonsensical, expected outcomes likely mix acceptance and rejection depending on the harness.
