# Research: sources/bpf-next/arch/parisc/math-emu/driver.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/driver.c`
- Purpose: trap entry glue from kernel exception handling into the PA-RISC math emulator. It copies FP registers into the layout expected by emulator code, calls `decode_fpu`, writes back results, and raises Linux signals if needed.
- Important symbols/deps: `handle_fpe`, `struct pt_regs`, `regs->fr`, `decode_fpu`, `force_sig_fault`, and clearing FP trap bit `regs->fr[0] &= ~(1ULL << 38)` for `SIGFPE`. Risk/study notes: visible call `decode_fpu(frcopy, 0x666)` is notable because the callee signature expects a `trap_counts[]` pointer; safety appears to rely on the shown code not dereferencing it meaningfully.
