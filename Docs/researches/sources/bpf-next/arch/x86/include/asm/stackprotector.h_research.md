# Research: sources/bpf-next/arch/x86/include/asm/stackprotector.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/stackprotector.h`
- x86 stack-canary support. Declares per-CPU `__stack_chk_guard` and provides `boot_init_stack_canary()` / `cpu_init_stack_canary()`.
- Integration is early boot and idle-task initialization. Risk: comments matter here; `boot_init_stack_canary()` must run in non-returning / non-tail-call-optimized contexts or the freshly changed canary can be checked incorrectly.
