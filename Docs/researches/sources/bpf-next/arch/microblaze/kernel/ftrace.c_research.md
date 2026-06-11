# Research: sources/bpf-next/arch/microblaze/kernel/ftrace.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/ftrace.c`
Implements MicroBlaze-specific ftrace text patching and function-graph return hooking. Core pieces are `prepare_ftrace_return()`, `ftrace_modify_code()`, `ftrace_make_nop()`, `ftrace_make_call()`, and dynamic updates to `ftrace_call`/`ftrace_call_graph`; it integrates directly with `mcount.S` and cacheflush. Risk centers on runtime text modification, exception-table fault recovery around patch stores, and global saved-instruction state that assumes uniform instrumentation shape.
