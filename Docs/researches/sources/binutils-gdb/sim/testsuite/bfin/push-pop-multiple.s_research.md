# Research: sources/binutils-gdb/sim/testsuite/bfin/push-pop-multiple.s

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/push-pop-multiple.s`
- Purpose/integration: exhaustive push/pop-multiple coverage for `(R7:x)`, `(P5:x)`, and combined `(R7:x, P5:x)` forms.
- Key mechanics: macro-generates tests that push ranges to stack, overwrite registers with garbage, pop them back, and verify each restored value.
- Risks/study notes: strong ABI-style regression for stack layout ordering; failures can pinpoint incorrect register ordering or width in multi-register stack ops.
