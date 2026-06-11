# Research: sources/binutils-gdb/gdb/testsuite/gdb.server/extended-remote-restart.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.server/extended-remote-restart.c`
Fork-based extended-remote restart target where parent and child both hit `breakpt()` and then sleep forever. This gives GDB a stable multiprocess remote target for restart and process-selection behavior.
