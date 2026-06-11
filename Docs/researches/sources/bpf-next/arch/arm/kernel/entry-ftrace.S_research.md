# Research: sources/bpf-next/arch/arm/kernel/entry-ftrace.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/entry-ftrace.S`
Purpose: ARM assembly glue for mcount, dynamic ftrace, function-graph tracing, and optional regs tracing. Important symbols/config: `__gnu_mcount_nc`, `ftrace_caller`, `ftrace_regs_caller`, graph variants, `return_to_handler`, and init trampolines. Dependencies/integration: paired closely with `ftrace.c`, compiler `-pg` calling conventions, and unwind metadata. Risks/study: stack/register choreography is exacting; even small changes can break tracing or unwinding.
