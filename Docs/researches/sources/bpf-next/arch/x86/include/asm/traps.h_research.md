# Research: sources/bpf-next/arch/x86/include/asm/traps.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/traps.h`
Purpose: common x86 trap-handling declarations and a few inline helpers around exception state, debug traps, and IRQ-flag restoration.

Important symbols/configuration: on `CONFIG_X86_64`, declares entry/repair helpers like `sync_regs()`, `fixup_bad_iret()`, and `vc_switch_off_ist()`. `get_si_code()` maps debug register state to `TRAP_TRACE`, `TRAP_HWBKPT`, or `TRAP_BRKPT`. `CONFIG_X86_F00F_BUG` adds `handle_invalid_op`; `CONFIG_VMAP_STACK` adds `handle_stack_overflow`.

Dependencies/integration: depends on `pt_regs`, debug register bits (`DR_STEP`, `DR_TRAP*`), signal trap codes, page-fault bits, and local IRQ helpers. It is a front-door header for arch trap code and signal/reporting glue.

Risks/study notes: `cond_local_irq_enable/disable()` only act if saved `EFLAGS.IF` was set, so callers must pass the correct trap frame. Many declarations are `noinstr`/`notrace`, signaling that instrumentation would be unsafe in these paths.
