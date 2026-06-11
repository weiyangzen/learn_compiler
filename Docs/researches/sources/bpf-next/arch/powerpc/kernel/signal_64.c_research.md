# Research: sources/bpf-next/arch/powerpc/kernel/signal_64.c

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/signal_64.c`
- Purpose: native 64-bit PPC signal delivery and `rt_sigreturn`, plus `swapcontext`, with support for Altivec/VSX and optional transactional memory.
- Important symbols/config: `struct rt_sigframe`, `unsafe_setup_sigcontext()`, `setup_tm_sigcontexts()`, `__unsafe_restore_sigcontext()`, `restore_tm_sigcontexts()`, `handle_rt_signal64()`, `setup_trampoline()`, `SYSCALL_DEFINE0(rt_sigreturn)`, `SYSCALL_DEFINE3(swapcontext)`. `UCONTEXTSIZEWITHOUTVSX` enforces older ucontext ABI compatibility.
- Dependencies: depends on `asm/sigcontext.h`, `asm/ucontext.h`, VDSO `sigtramp_rt64`, text/user-copy helpers, TM helpers (`tm_recheckpoint`, `tm_reclaim_current`), and function descriptor handling for ELFv1 vs ELFv2 signal handlers.
- Integration role: native 64-bit signal ABI implementation. It sets up user-visible `ucontext` and optional linked transactional `ucontext`, and restores task/thread register state on return.
- Risks: TM restore is particularly delicate because page faults after setting `MSR[TS]` are unsafe; handler entry setup differs by ABI (`is_elf2_task()` vs function descriptor), so wrong assumptions break userspace; signal frame layout must remain ABI-stable.
- Study notes: compare with `signal_32.c` to see the same concepts with different frame formats. `setup_trampoline()` is the fallback when no VDSO trampoline exists.
