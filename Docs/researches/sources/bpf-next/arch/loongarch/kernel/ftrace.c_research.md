# Research: sources/bpf-next/arch/loongarch/kernel/ftrace.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/ftrace.c`
Purpose: function-graph tracing support for the non-dynamic `_mcount` model by locating and rewriting the saved return address in a traced frame. Important symbols are `ftrace_get_parent_ra_addr()` and `prepare_ftrace_return()`, which scan backward from the `_mcount` callsite for RA-save and stack-allocation instructions using `is_ra_save_ins()` / `is_stack_alloc_ins()`. Dependencies are LoongArch instruction decoding helpers, ftrace graph core (`function_graph_enter`, `ftrace_graph_stop`), and current task tracing flags. Integration role: arch hook that turns a normal return into `return_to_handler` for function graph tracer. Risk: bounded backward scan (`limit = 32`) assumes psABI-conforming prologues close to `_mcount`; unusual compiler output or prologue changes can stop tracing and WARN.
