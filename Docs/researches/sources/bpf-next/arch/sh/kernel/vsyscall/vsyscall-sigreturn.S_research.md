# Research: sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall-sigreturn.S

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall-sigreturn.S`
- Purpose: implements vDSO signal trampoline entry points and unwind metadata.
- Important symbols: `__kernel_sigreturn` and `__kernel_rt_sigreturn` load syscall number into `r3`, execute `trapa #0x10`, and include `.eh_frame` FDEs/CIE for unwinding.
- Dependencies/integration: included into `vsyscall-trapa.S`; syscall numbers come from `asm/unistd.h`; these symbols are exported by the vDSO version script.
- Risks/study notes: exact instruction sequence and alignment are ABI-visible to libc/signal restoration; unwind data must stay synchronized with text labels.
