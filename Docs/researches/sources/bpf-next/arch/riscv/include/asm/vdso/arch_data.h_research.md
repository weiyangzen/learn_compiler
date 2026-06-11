# Research: sources/bpf-next/arch/riscv/include/asm/vdso/arch_data.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/vdso/arch_data.h`
Architecture-specific VDSO data-page extension for hwprobe caching. `vdso_arch_data` stores per-key “all CPUs” hwprobe answers, a homogeneous-CPU flag, and a readiness flag. Integration role is fast userland capability queries without syscalls.
