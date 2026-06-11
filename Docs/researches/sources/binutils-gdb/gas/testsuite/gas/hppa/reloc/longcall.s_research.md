# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/longcall.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/longcall.s`
- Purpose: Long-distance branch/call relocation test.
- Important symbols/configuration: `foo` calls `bar`, then inserts `.blockz 262144` before return sequence; `bar` is a tiny callee.
- Dependencies/integration: Tests whether GAS/linker handle a call whose final displacement may exceed short-range assumptions.
- Risks/study notes: Distance, not semantics, is the point.
