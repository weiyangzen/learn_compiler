# Research: sources/bpf-next/samples/seccomp/bpf-direct.c

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/seccomp/bpf-direct.c`
- Purpose / key symbols: x86-only seccomp sample that manually builds a BPF filter allowing only constrained `read`, `write`, `exit`, and signal-return syscalls, and installs a `SIGSYS` emulator that rewrites trapped `write(stderr, ...)` into stdout output.
- Dependencies / integration / risks / study notes: depends on `prctl(PR_SET_NO_NEW_PRIVS/PR_SET_SECCOMP)`, `struct seccomp_data`, ucontext register layout, and architecture-specific register constants; integration role is raw classic-BPF seccomp programming without helper macros; study note is that it demonstrates `SECCOMP_RET_TRAP` plus userspace emulation, but only for `__i386__`/`__x86_64__`.
