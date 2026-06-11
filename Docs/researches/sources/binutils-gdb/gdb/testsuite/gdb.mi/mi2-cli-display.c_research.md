# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi2-cli-display.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi2-cli-display.c`
Minimal stepping/display target for MI-vs-CLI display interaction. `do_tests` increments `x` four times to provide multiple sequential source stops, and `main` calls it with a constant. No dependencies beyond standard C runtime. Study note: intentionally tiny so display/update behavior is isolated from control-flow noise.
