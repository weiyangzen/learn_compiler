# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/align3.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/align3.s`
- Purpose: Mixed space/subspace and alignment behavior around an intervening `.blockz` and a procedure.
- Important symbols/configuration: Declares `$PRIVATE$/$DATA$` and `$TEXT$/$CODE$`, emits `.blockz 4`, then inside `main:` re-enters spaces/subspaces before a small procedure.
- Dependencies/integration: Tests whether repeated space/subspace directives around labels/procedures preserve correct section state.
- Risks/study notes: Interesting because section directives appear both before and after `main:`.
