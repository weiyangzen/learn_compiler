# Research: sources/bpf-next/arch/x86/entry/vdso/vdso32/sigreturn.S

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/sigreturn.S`
- Purpose and key symbols: 32-bit vDSO signal-return trampolines `__kernel_sigreturn` and `__kernel_rt_sigreturn`, with detailed DWARF CFI via `STARTPROC_SIGNAL_FRAME` and explicit landing-pad labels.
- Dependencies, integration, risks, study notes: uses `int $0x80` with syscall numbers from `asm/unistd_32.h`; comments document a current libgcc unwinder bug that forces byte-exact instruction sequences and a leading `nop`, making this file unusually fragile despite its small size.
