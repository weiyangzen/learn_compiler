# Research: sources/binutils-gdb/sim/testsuite/h8300/cmpw.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/cmpw.s`
- Purpose/integration: word-sized compare coverage across all CPUs where legal, with `h8sx` 3-bit immediate, non-`h8300` 16-bit immediate, a negative-immediate ordering case, and register-register comparison.
- Important symbols/deps: `sim_cpu` gates instruction availability; macros validate both 16-bit (`test_h_gr16`) and enclosing 32-bit register state (`test_h_gr32`).
- Risks/study notes: useful for understanding ISA availability differences between base H8 and later cores; CCR checks are again left as `fixme`, so signed/unsigned flag semantics are only indirectly exercised by branches.
