# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/watchpoint-basic.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/watchpoint-basic.cpp`
Richer GPU watchpoint test where `kernel` alternates writes to `*val1` and `*val2` with `WAIT_MEM` barriers and then spins with many sleeps to avoid end-of-kernel misses. Host-side globals `global_ptr1`, `global_ptr2`, and `host_global` let tests compare device and host watchpoints across two launches.
