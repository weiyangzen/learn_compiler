# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/interrupt-twice.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/interrupt-twice.cpp`
GPU hang test: device `loop()` sleeps forever with `__builtin_amdgcn_s_sleep`, `kern` invokes it, and host arms `gdb_watchdog(30)` before synchronizing. The explicit watchdog dependency is the important configuration, making repeated interrupt handling safe for the testsuite.
