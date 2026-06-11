# Research: sources/bpf-next/arch/um/include/asm/stacktrace.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/stacktrace.h`
- Purpose: stack-trace support for UML.
- Important symbols: `struct stack_frame`, `struct stacktrace_ops`, `get_frame_pointer()`, `get_stack_pointer()`, `dump_trace()`.
- Dependencies/integration: depends on frame-pointer config and UML register helpers.
- Risks/study notes: reliability of unwinding is conditional on `CONFIG_FRAME_POINTER`; otherwise `get_frame_pointer()` returns `0`.
