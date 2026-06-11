# Research: sources/bpf-next/arch/powerpc/kernel/signal_32.c

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/signal_32.c`
- Purpose: 32-bit PowerPC signal delivery/return path, including 32-bit tasks on PPC64 compat. Builds legacy `sigframe` and realtime `rt_sigframe`, saves/restores GPR/FPR/Altivec/VSX/SPE/TM state, and implements `sigreturn`, `rt_sigreturn`, `swapcontext`, and `debug_setcontext`.
- Important symbols/config: `struct sigframe`, `struct rt_sigframe`, `get_min_sigframe_size_32()`, `handle_signal32()`, `handle_rt_signal32()`, `restore_user_regs()`, `restore_tm_user_regs()`, `do_setcontext()`. Many paths are split by `CONFIG_PPC64`, `CONFIG_VSX`, `CONFIG_ALTIVEC`, `CONFIG_SPE`, `CONFIG_PPC_TRANSACTIONAL_MEM`.
- Dependencies: relies on `signal.h` helpers like `get_sigframe()`/`signal_fault()`, low-level register save helpers (`unsafe_copy_*`, `flush_*_to_thread`, `load_*_state`), VDSO trampoline symbols, and thread state fields in `current->thread`.
- Integration role: this is the architecture ABI boundary for user signal frames and ucontext on 32-bit PPC; syscall table entries in `syscall.tbl` route `sigreturn`, `rt_sigreturn`, `swapcontext`, and `debug_setcontext` here.
- Risks: user-controlled frame parsing is complex; partial-copy failure after register mutation can force SIGSEGV; TM restore forbids page-faulting accesses after TS bits are set; compat/ucontext size checks around VSX are ABI-sensitive.
- Study notes: track the two save/restore layers separately: plain signal state vs TM checkpoint/speculative state. The code uses `unsafe_*` uaccess windows heavily, so error labels are part of the control flow design.
