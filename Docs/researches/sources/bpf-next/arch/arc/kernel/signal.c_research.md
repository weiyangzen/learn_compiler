# Research: sources/bpf-next/arch/arc/kernel/signal.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/signal.c`
This is ARC signal delivery/return logic, centered on `rt_sigreturn`, `setup_rt_frame()`, `stash_usr_regs()`, `restore_usr_regs()`, `do_signal()`, and `do_notify_resume()`. It copies ARC register state into `ucontext`, handles ARCv2 extra registers, relies on `SA_RESTORER` user stubs, clears delay-slot state before entering handlers, and rewrites restartable syscalls by backing up `ret` by ISA-specific trap length. Integration role is the user-visible signal ABI. Risks: user-copy and frame layout are ABI-critical, and the delay-slot / syscall-restart handling is easy to regress.
