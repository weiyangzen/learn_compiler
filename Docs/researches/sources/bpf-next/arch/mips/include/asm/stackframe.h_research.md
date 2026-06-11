# Research: sources/bpf-next/arch/mips/include/asm/stackframe.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/stackframe.h`
- Core exception/context-switch assembly macros for saving/restoring `pt_regs` state, stack switching, CFI emission, and CP0 status transitions; this is the low-level contract between entry/return assembly and the C-visible register layout from `asm-offsets.h`.
- Important symbols: `SAVE_SOME/ALL`, `RESTORE_SOME/ALL`, `get_saved_sp`, `set_saved_sp`, `CLI/STI/KMODE`, `STATMASK`, plus many CPU/config branches (`CONFIG_SMP`, `CONFIG_64BIT`, `CONFIG_CPU_*`, `CONFIG_EVA`, Octeon, SmartMIPS, MIPSR6); dependencies include `asm.h`, `asmmacro.h`, `mipsregs.h`, `thread_info.h`, and the `kernelsp` array symbol.
- Risks/study notes: extremely ABI/layout-sensitive to `struct pt_regs` offsets and thread-info placement; speculative-execution and CPU-erratum workarounds are embedded here, so edits can silently break exception return, unwinding, or per-CPU stack handling.
