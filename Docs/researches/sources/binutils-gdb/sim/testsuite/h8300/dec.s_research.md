# Research: sources/binutils-gdb/sim/testsuite/h8300/dec.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/dec.s`
- Purpose/integration: tests decrement forms `dec.b`, `dec.w #1/#2`, and `dec.l #1/#2`, with width-appropriate register assertions and CPU gating for non-base-H8 forms.
- Important symbols/deps: `sim_cpu` guards 16/32-bit variants; `test_h_gr16`/`test_h_gr32` encode expected post-decrement values from the `0xa5a5...` seed.
- Risks/study notes: CCR behavior is documented but not asserted; good file for seeing how the suite models subregister effects propagating into `er0`.
