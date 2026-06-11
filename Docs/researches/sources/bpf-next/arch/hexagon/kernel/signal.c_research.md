# Research: sources/bpf-next/arch/hexagon/kernel/signal.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/signal.c`
Purpose: signal frame setup, delivery, restart, and `rt_sigreturn`. Key items: `rt_sigframe` carries trampoline words, `siginfo`, and `ucontext`; `setup_sigcontext()`/`restore_sigcontext()` translate register state; `setup_rt_frame()` writes unwind magic, saves context/mask/altstack, and redirects ELR/LR/PSP to handler + vDSO trampoline; `do_signal()` handles restartable syscalls and delivery. Dependencies/integration: depends on `struct hexagon_vdso`, `sigcontext`, `pt_regs`, uaccess helpers, and generic signal core. Risks/study: restore code does not reload every saved field shown in setup; comments say only `rt_frame` flavor is used.
