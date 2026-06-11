# Research: sources/binutils-gdb/sim/testsuite/bfin/c_mode_supervisor.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_mode_supervisor.S`
Supervisor-mode interrupt routing test. The boot code installs full event vectors, stays in supervisor mode, raises IVG 2 and 5–15, then checks handler-written registers and saved `I/M` state. Integration role is end-to-end mode and interrupt semantics; the file is useful as a reference for which return instruction (`RTN`, `RTI`, `RTX`) each event type should use.
