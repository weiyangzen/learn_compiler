# Research: sources/bpf-next/arch/arm/kernel/ftrace.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/ftrace.c`
Purpose: ARM dynamic ftrace and function-graph runtime patching implementation. Important symbols/config: ARM/Thumb `NOP` replacement for `push {lr}; bl __gnu_mcount_nc`, `arch_ftrace_update_code()`, address adjustment for init text, branch generation via `arm_gen_branch*_`, `ftrace_modify_code()`, make-call/make-nop paths, and graph-caller enable/disable. Dependencies/integration: works with `entry-ftrace.S`, text patching, stop_machine, module PLTs, unwind support, and tracing core. Risks/study: code-patching correctness and init-text veneer handling are the main tricky parts.
