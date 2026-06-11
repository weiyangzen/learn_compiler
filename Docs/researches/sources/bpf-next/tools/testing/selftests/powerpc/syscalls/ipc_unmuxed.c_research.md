# Research: sources/bpf-next/tools/testing/selftests/powerpc/syscalls/ipc_unmuxed.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/syscalls/ipc_unmuxed.c`
Purpose: sanity test that unmuxed SysV IPC syscalls exist and return something other than `ENOSYS`. Important pattern: `DO_TEST` macro creates stubs that invoke each syscall with dummy args and treat `ENOSYS` as failure; `tests_done==0` becomes skip to signal stale headers. Integration role: ABI presence check, not semantic validation. Risks/study notes: intentionally passes bogus arguments, so any errno except `ENOSYS` counts as success.
