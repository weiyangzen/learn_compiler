# Research: sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_nested_bot.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_nested_bot.s`
Variant of nested-loop testing where inner and outer loops share the same bottom label or partially overlap at the bottom. This stresses the simulator’s handling of loop-bottom retirement and re-entry, which is more fragile than the cleanly nested case. Study note: label reuse such as `end3`/`end4` is the point of the test, not an accident.
