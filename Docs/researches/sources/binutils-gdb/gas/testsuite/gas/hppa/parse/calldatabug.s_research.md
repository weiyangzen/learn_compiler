# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/calldatabug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/calldatabug.s`
- Purpose: Regression coverage for call argument layout, especially mixed integer/floating arguments and call descriptors.
- Important symbols/configuration: Defines `error__3AAAiidi`, `ok__3AAAidi`, and `main`; uses `.CALL ARGW...` metadata, frame setup, FP load/store (`fldds`, `fstds`), and a format string `"%d %lf %d\n"`.
- Dependencies/integration: Calls imported `printf` and `__main`; depends on HPPA calling convention directives and correct FP/integer argument placement.
- Risks/study notes: Good study target for how `.CALLINFO`, `.CALL`, and stack frame conventions interact with mixed GR/FR arguments.
