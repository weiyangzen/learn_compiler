# Research: sources/bpf-next/arch/mips/kernel/mcount.S

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/mcount.S`
Purpose: MIPS `_mcount`/ftrace assembly trampoline for function entry tracing and function-graph tracing.

Key symbols/configuration: save/restore macros, `_mcount`, `ftrace_caller`, `ftrace_call`, `ftrace_graph_call`, `ftrace_graph_caller`, and `return_to_handler`. Behavior splits sharply on `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FUNCTION_GRAPH_TRACER`, `CONFIG_32BIT`, and `KBUILD_MCOUNT_RA_ADDRESS`.

Dependencies/integration: paired tightly with `ftrace.c` runtime patching. It relies on MIPS calling convention details, delay slots, `_stext/_etext` for module-vs-core callsite adjustment, and `prepare_ftrace_return()`/`ftrace_return_to_handler()` C helpers.

Risks/study notes: 32-bit legacy ABI stack adjustment is explicitly compensated. Function-graph mode must correctly locate or synthesize the caller’s saved return address, including leaf-function handling.
