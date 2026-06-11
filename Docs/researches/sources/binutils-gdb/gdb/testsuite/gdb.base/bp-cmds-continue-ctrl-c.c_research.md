# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/bp-cmds-continue-ctrl-c.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bp-cmds-continue-ctrl-c.c`
Purpose: infinite-loop inferior for breakpoint-command scripts that continue execution until interrupted. `foo` just `usleep`s briefly, giving a tight but stoppable loop; the harness is expected to inject Ctrl-C behavior.
