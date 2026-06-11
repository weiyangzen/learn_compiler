# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/reduce2.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/reduce2.s`
- Purpose: Relocation reduction for text literals and FP constants under explicit spaces/subspaces.
- Important symbols/configuration: Defines literals `L$P0000`, `L$C0000`, `L$C0001`; function `g` uses `T'...` addressing to load a double into `%fr4`; `main` compares returned FP value and aborts on mismatch.
- Dependencies/integration: Imports `$global$`, `$$dyncall`, `abort`, `exit`; exercises `T'` relocations, FP loads, and section switching between `$LIT$` and `$CODE$`.
- Risks/study notes: Strong study case for literal-pool addressing and relocation reduction in mixed text/literal spaces.
