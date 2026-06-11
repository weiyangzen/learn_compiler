# Research: sources/bpf-next/arch/sh/kernel/ftrace.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/ftrace.c`
- Purpose: dynamic ftrace text patching and function-graph support for SH; `ftrace_make_nop/call()` swap callsites, `ftrace_update_ftrace_func()` repoints `ftrace_call`, and `prepare_ftrace_return()` hooks return addresses for graph tracing.
- Integration: uses NMI-safe deferred text modification (`nmi_running`, `MOD_CODE_WRITE_FLAG`) plus cache flushing after patching; function-graph mode also patches `ftrace_graph_call`. Risk/study: correctness depends on exact instruction templates (`MCOUNT_INSN_SIZE`, `GRAPH_INSN_OFFSET`) and careful concurrent text modification rules.
