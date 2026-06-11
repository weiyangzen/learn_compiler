# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/unit2.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/unit2.s`
- Purpose: PA2.0 unit instruction coverage using `*` completer forms.
- Important symbols/configuration: `.LEVEL 2.0`; mirrors `unit.s` with `uxor,*...` and `uaddcm,*...`, including `uaddcm,tc,*...`.
- Dependencies/integration: Confirms PA2.0 acceptance of starred unit completers.
- Risks/study notes: Limited opcode variety, but it isolates syntax changes introduced by PA2.0.
