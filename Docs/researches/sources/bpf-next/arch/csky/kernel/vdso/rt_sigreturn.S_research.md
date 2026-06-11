# Research: sources/bpf-next/arch/csky/kernel/vdso/rt_sigreturn.S

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/vdso/rt_sigreturn.S`
Implements the vDSO trampoline `__vdso_rt_sigreturn` by setting the syscall ID and trapping into the kernel. It is the userspace return path used by signal delivery code.
