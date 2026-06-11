# Research: sources/bpf-next/arch/x86/include/asm/fpu/api.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/fpu/api.h`
Primary public FPU control API for kernel code: `kernel_fpu_begin/end`, `fpregs_lock*`, xfeature queries, trap helpers, boot/resume hooks, and KVM guest-fpstate operations. It depends on bottom-half/preemption semantics and `struct fpu`/`fpstate`; the biggest study point is context discipline, because misuse around preemption/softirq/user restore paths can corrupt live FPU state.
