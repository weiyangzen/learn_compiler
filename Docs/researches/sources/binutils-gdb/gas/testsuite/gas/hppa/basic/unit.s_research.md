# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/unit.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/unit.s`
- Purpose: Unit instruction syntax coverage for PA-RISC 1.1.
- Important symbols/configuration: `.level 1.1`; covers `uxor`, `uaddcm`, `uaddcmt`, and `uaddcm,tc` with completers like `sbz/shz/sdc/sbc/shc/tr/nbz/nhz/ndc/nbc/nhc`.
- Dependencies/integration: Validates the HPPA assembler’s handling of unit-op completers and tri-register forms.
- Risks/study notes: Mostly parser coverage; good study target for understanding HPPA condition/result completer families outside the arithmetic core ops.
