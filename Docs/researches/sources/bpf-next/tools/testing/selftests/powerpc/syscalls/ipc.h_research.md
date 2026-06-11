# Research: sources/bpf-next/tools/testing/selftests/powerpc/syscalls/ipc.h

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/syscalls/ipc.h`
Purpose: macro list of individual SysV IPC syscall numbers to test if defined by headers. Integration role: included twice by `ipc_unmuxed.c`, once to generate per-syscall functions and once to run them. Study note: this X-macro style keeps the syscall list centralized.
