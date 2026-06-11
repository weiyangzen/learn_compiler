# Research: sources/bpf-next/arch/mips/include/asm/Kbuild

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/Kbuild`
Purpose: declares generated and generic-exported MIPS headers. Key configuration: generates syscall table/unistd-number headers for `n32/n64/o32`; aliases several headers to generic versions (`kvm_para.h`, `mcs_spinlock.h`, `user.h`, etc.). Integration: build-system metadata for exported asm include layout.
