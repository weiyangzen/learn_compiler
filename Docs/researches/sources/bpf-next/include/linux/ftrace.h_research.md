# Research: sources/bpf-next/include/linux/ftrace.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/ftrace.h`
Purpose: main public/internal kernel tracing header for function tracing, dynamic ftrace patching, direct calls, function graph tracing, filter management, and arch hooks. Key symbols/configuration: `struct ftrace_ops`, `struct dyn_ftrace`, `struct ftrace_regs`, many `FTRACE_OPS_FL_*` and `FTRACE_FL_*` flags, registration/filter APIs, graph-tracer types, and extensive `CONFIG_FUNCTION_TRACER`/`CONFIG_DYNAMIC_FTRACE`/`CONFIG_FUNCTION_GRAPH_TRACER` feature partitioning. Dependencies/integration: reaches into arch code (`asm/ftrace.h`), module/kallsyms lookup, text patching, RCU/list traversal, tracing buffers, stack tracer, syscall tracing, and jump-label/static-key infrastructure. Risks/study notes: this header is contract-heavy and stateful; correctness depends on config combinations, arch support, text-modification invariants, and callback flag compatibility (`SAVE_REGS`, `IPMODIFY`, direct calls), so read comments around registration and patching semantics carefully.
