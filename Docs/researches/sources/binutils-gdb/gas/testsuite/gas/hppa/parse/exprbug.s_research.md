# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/exprbug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/exprbug.s`
- Purpose: Expression handling regression for label subtraction and section-relative data layout.
- Important symbols/configuration: Exports `icode` and `szicode`; uses `.word ic_argv1-icode`, `.word ic_path-icode`, `.blockz 4096`, and `szicode-icode`.
- Dependencies/integration: Exercises relocation reduction for same-section symbol differences and large zero-filled blocks.
- Risks/study notes: Good study file for how GAS resolves intra-section expressions without emitting relocations.
