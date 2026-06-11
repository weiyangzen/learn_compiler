# Research: sources/bpf-next/arch/um/kernel/skas/stub_exe.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/skas/stub_exe.c`
Purpose: standalone `_start` program for the helper userspace process that maps stub code/data, installs signal handlers, and either enables seccomp trapping or enters ptrace mode. Important symbols: `real_init()`, naked `_start()`, inline BPF seccomp filter, `struct stub_init_data`. Dependencies: raw syscalls via `stub_syscall*`, `stub-data.h`, generated offsets, signal ABI layout, `PR_SET_NO_NEW_PRIVS`, `execveat`-delivered image from host. Integration role: converts the embedded stub ELF into a minimal userspace runtime that shares mapped stub pages with the UML kernel. Risks/study notes: seccomp filter is location-sensitive and only permits syscalls from the stub page, but comments in `stub.c` indicate the design is still not fully hardened; close-range and signal-mask assumptions are host-kernel-version sensitive.
