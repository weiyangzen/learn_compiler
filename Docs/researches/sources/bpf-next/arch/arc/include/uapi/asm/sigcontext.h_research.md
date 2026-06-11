# Research: sources/bpf-next/arch/arc/include/uapi/asm/sigcontext.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/uapi/asm/sigcontext.h`
Defines user-visible `struct sigcontext` as `user_regs_struct` plus ARCv2 extension registers. Integration role is signal-frame ABI. Study note: this file is the stable userspace counterpart to the kernel-only `pt_regs` definitions.
