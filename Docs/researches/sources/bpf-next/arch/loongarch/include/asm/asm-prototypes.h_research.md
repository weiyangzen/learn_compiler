# Research: sources/bpf-next/arch/loongarch/include/asm/asm-prototypes.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/asm-prototypes.h`
Purpose: declarations for assembly-callable low-level functions. Key items: includes several arch subsystems, declares 128-bit runtime helpers when supported, fork return trampolines (`ret_from_fork`, `ret_from_kernel_thread`), and KVM/FPU/LSX/LASX save/restore entry points. Dependencies/integration: assembly and low-level C code share these prototypes. Risks/study: function attributes like `noinstr` and `__no_stack_protector` show these are sensitive entry paths.
