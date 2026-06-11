# Research: sources/bpf-next/arch/x86/include/asm/stacktrace.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/stacktrace.h`
- Stack classification and walking support. Defines `stack_type`, `stack_info`, frame-pointer/stack-pointer helpers, `stack_frame` types, and declarations to identify task/entry/exception stacks.
- Integration is debugging, unwinding, NMI/exception diagnostics, and safe stack-bound checks. Risks: behavior varies with `CONFIG_FRAME_POINTER`, and helpers must understand multiple stack classes including CPU entry areas.
