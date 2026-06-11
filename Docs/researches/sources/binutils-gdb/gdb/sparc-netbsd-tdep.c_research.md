# Research: sources/binutils-gdb/gdb/sparc-netbsd-tdep.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc-netbsd-tdep.c`
NetBSD 32-bit SPARC ABI support: regset layout, signal-trampoline detection/unwinding, “new syscall” trap stepping, and OS ABI initialization. Important pieces are `sparc32nbsd_gregmap`, `sparc32nbsd_sigcontext_saved_regs`, the sigcontext frame unwinder, and `sparcnbsd_step_trap`; dependencies include generic NetBSD hooks, SVR4 solib support, and shared SPARC frame/window logic. Risks/study notes: signal unwinding relies on fixed on-stack `sigcontext` layout and StackGhost decoding of `%i7`; core-file support has special-case logic because traditional NetBSD core notes may pack FP state into the same section.
