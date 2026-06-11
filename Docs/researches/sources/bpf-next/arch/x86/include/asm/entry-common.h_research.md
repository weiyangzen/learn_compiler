# Research: sources/bpf-next/arch/x86/include/asm/entry-common.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/entry-common.h`
- Purpose: common helpers for entry/exit to user mode on x86.
- Important symbols: `arch_enter_from_user_mode()`, `arch_exit_work()`, `arch_exit_to_user_mode_prepare()`, `arch_exit_to_user_mode()`.
- Dependencies/integration: ties together debug-entry checks, user-return notifiers, IO bitmap reload, lazy FPU restore, FRED stack update, compat status cleanup, and IBPB-on-exit mitigation.
- Risks/study notes: this is security-sensitive glue: speculation barriers, FPU state assertions, and compat flag clearing all happen at privilege-boundary transitions.
