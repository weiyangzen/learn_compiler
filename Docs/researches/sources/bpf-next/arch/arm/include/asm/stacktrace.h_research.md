# Research: sources/bpf-next/arch/arm/include/asm/stacktrace.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/stacktrace.h`
Purpose: ARM stack frame representation and unwinder entry helpers. Key symbols/config: `struct stackframe`, `on_thread_stack()`, `arm_get_current_stackframe()`, `unwind_frame()`, `walk_stackframe()`, `dump_backtrace()`. Dependencies/integration: tied to ptrace regs, section-range helpers, kretprobes, and frame-pointer unwinder config. Risks/study notes: `fp` means `r7` on Thumb-2 and `r11` otherwise; entry-text detection influences unwinder behavior.
