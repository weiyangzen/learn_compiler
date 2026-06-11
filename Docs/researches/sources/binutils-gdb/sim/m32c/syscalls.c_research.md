# Research: sources/binutils-gdb/sim/m32c/syscalls.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/syscalls.c`
Implements host-facing syscall emulation for M32C newlib-style software traps. It marshals arguments from registers/stack differently for A16 vs A24 (`arg()`), copies buffers between target memory and host memory, and handles a subset of syscalls including `exit`, `open`, `close`, `read`, `write`, `gettimeofday`, `kill`, and heap-top tracking via syscall `11`. Integration role spans both standalone and GDB modes because callbacks may be provided by libsim or it may fall back to host libc syscalls directly. Risks: syscall coverage is partial, ABI handling is manual, and several results are funneled through global `step_result` side effects rather than a structured trap path.
