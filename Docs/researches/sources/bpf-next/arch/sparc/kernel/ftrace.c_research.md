# Research: sources/bpf-next/arch/sparc/kernel/ftrace.c

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/ftrace.c`
Purpose: SPARC ftrace text-patching backend plus function-graph return hook preparation. Important symbols: `ftrace_nop`, `ftrace_call_replace()`, `ftrace_modify_code()`, `ftrace_make_nop()`, `ftrace_make_call()`, `ftrace_update_ftrace_func()`, `prepare_ftrace_return()`. Dependencies: dynamic ftrace, atomic instruction patching via `cas`, instruction cache flush, function graph tracer core. Integration role: rewrites callsites between NOP and call instructions and redirects returns to `return_to_handler` when graph tracing is active. Risks/study notes: offset math is 32-bit signed and architecture-specific; patching relies on exception-table fixup to tolerate inaccessible text.
