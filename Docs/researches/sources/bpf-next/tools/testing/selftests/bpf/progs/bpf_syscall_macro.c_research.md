# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_syscall_macro.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_syscall_macro.c`
Macro-validation program for syscall register extraction: compares `PT_REGS_PARM*_SYSCALL` access from a kprobe on `sys_prctl` with strongly typed `BPF_KSYSCALL(prctl_enter)`/`splice_enter` hooks, storing all observed args in globals. Role is ABI/tooling coverage for syscall wrapper macros across arch-specific `SYS_PREFIX`.
