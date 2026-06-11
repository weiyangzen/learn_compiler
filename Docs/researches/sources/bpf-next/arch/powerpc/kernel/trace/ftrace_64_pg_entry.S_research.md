# Research: sources/bpf-next/arch/powerpc/kernel/trace/ftrace_64_pg_entry.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/trace/ftrace_64_pg_entry.S`
- Purpose: PPC64 assembly entry/exit stubs for classic `_mcount`-based ftrace and function graph tracing.
- Important symbols/config: exports `ftrace_caller`, `ftrace_call`, optional `ftrace_graph_call`/`ftrace_graph_caller`, `_mcount`, `return_to_handler`, and reserves `.tramp.ftrace.text`/`.init` space. Uses TOC switching, saves LR/caller frame state, and tailors behavior under `CONFIG_FUNCTION_GRAPH_TRACER`.
- Integration/risk/study notes: C patchers rewrite branches targeting the labels defined here, so instruction layout is ABI. Study alongside `ftrace_64_pg.c` because trampoline initialization and runtime patching assume these exact labels and stack slots.
