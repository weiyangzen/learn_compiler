# Research: sources/bpf-next/samples/seccomp/dropper.c

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/seccomp/dropper.c`
- Purpose / key symbols: utility that installs a seccomp filter to force one syscall number on one audit architecture to return a chosen errno, or kill the process when `error == -1`, before `execv` of a target program.
- Dependencies / integration / risks / study notes: depends on `audit` arch constants, classic-BPF seccomp, `prctl`, and `execv`; integration role is a generic launcher for testing syscall-failure behavior under seccomp; visible risk is that it trusts user-supplied architecture/syscall numbers completely.
