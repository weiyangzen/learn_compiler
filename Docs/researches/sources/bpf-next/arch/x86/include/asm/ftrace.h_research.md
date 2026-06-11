# Research: sources/bpf-next/arch/x86/include/asm/ftrace.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/ftrace.h`
x86 ftrace integration header: defines mcount/fentry constants, symbol adjustment around IBT `ENDBR`, register extraction helpers for dynamic ftrace with args, direct-call tagging, and syscall symbol-name matching. It couples tracing trampolines with `pt_regs`, IBT, and syscall naming conventions; subtle risk areas are mixed configs (`FUNCTION_TRACER`, `DYNAMIC_FTRACE`, `HAVE_DYNAMIC_FTRACE_WITH_ARGS`) and instruction-pointer adjustments.
