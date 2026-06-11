# Research: sources/bpf-next/arch/csky/abiv2/mcount.S

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/mcount.S`
- Purpose: ftrace/mcount/function-graph tracing assembly for C-SKY ABI v2.
- Key symbols: `_mcount`, `ftrace_caller`, `ftrace_regs_caller`, `ftrace_graph_caller`, `return_to_handler`, helper macros for entry/exit save areas and patch sites (`ftrace_call`, `ftrace_graph_call`, `ftrace_regs_call`).
- Dependencies/integration: depends on `abi/entry.h` save macros, `asm/ftrace.h`, dynamic/static ftrace configs, function graph tracer hooks.
- Risks: stack layout comments are essential; wrong save/restore offsets break tracing or returns catastrophically.
- Study notes: patchable `nop32_stub` regions are the core of dynamic ftrace support.
