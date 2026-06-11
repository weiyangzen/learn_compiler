# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/applybug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/applybug.s`
- Purpose: Relocation-application regression using local label tables and self-relative offset patching.
- Important symbols/configuration: Data table `tab___2` of local labels, procedure `execute` that computes deltas from `L$0002`, writes halfwords into `optab`, then dispatches through offsets; `main` checks the produced string `"xyxyz"`.
- Dependencies/integration: Imports `$global$`, `$$dyncall`, `__main`, `strcmp`, `abort`, `exit`; uses `L'`/`R'` selectors, local label arithmetic, and `.comm` objects `optab`, `buf`, `p`.
- Risks/study notes: Strong relocation study case because correctness depends on label difference reduction and halfword stores of computed branch-table deltas.
