# Research: sources/bpf-next/arch/csky/kernel/vdso/Makefile

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/vdso/Makefile`
Describes how the C-SKY vDSO shared object is linked, stripped, converted to symbol-offset assembly, and embedded. Important pieces are `vdso-syms += rt_sigreturn`, `obj-vdso`, `vdso.lds`, `so2s.sh`, and the `vdsold` rule that only exports intended `__vdso_*` symbols. This is binary-tooling critical because it defines the vDSO ELF shape.
