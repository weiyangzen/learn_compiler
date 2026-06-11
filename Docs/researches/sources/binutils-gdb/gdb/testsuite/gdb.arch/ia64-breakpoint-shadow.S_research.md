# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/ia64-breakpoint-shadow.S

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/ia64-breakpoint-shadow.S`
Purpose: IA-64 displaced-stepping/breakpoint-shadow testcase using explicit bundling. `main` stores values to stack through `st8.rel`, uses `movl` in a bundle slot-sensitive sequence, and returns via `br.ret.sptk.many b0`. Integration role is verifying GDB preserves IA-64 bundle semantics when single-stepping relocated instructions. Risk/study note: bundle comments indicate slot constraints are intentional.
