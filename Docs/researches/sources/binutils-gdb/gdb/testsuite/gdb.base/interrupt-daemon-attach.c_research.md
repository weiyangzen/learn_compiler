# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/interrupt-daemon-attach.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/interrupt-daemon-attach.c`
Forks, records child PID in global `child_pid`, parent spins calling `marker`, child resets `alarm`, detaches with `setsid()`, and then spins. Integration role is attach/interrupt behavior for daemonized processes with a discoverable child PID; risk is intentional endless loops.
