# Research: sources/bpf-next/tools/testing/selftests/powerpc/syscalls/Makefile

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/syscalls/Makefile`
Purpose: build manifest for PowerPC syscall selftests `ipc_unmuxed` and `rtas_filter`. Important configuration: adds kernel headers and links against common harness/utils. Integration role: registers low-level syscall ABI tests in kselftest. Study note: no unusual flags beyond header includes.
