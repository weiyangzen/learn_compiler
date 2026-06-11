# Research: sources/bpf-next/kernel/trace/trace_functions_graph.c

Source group: `group-003950-7822989371c9`
Grouped report: `Docs/researches/groups/group-003950-7822989371c9_research.md`

## `sources/bpf-next/kernel/trace/trace_functions_graph.c`
Purpose: implements the function graph tracer, including entry/return event emission, duration accounting, optional argument/retval/retaddr capture, IRQ suppression logic, and graph-oriented pretty-printing.

- Important symbols: graph event emitters `__trace_graph_entry()`, `__trace_graph_retaddr_entry()`, `__trace_graph_return()`; runtime callbacks `trace_graph_entry()`, `trace_graph_entry_args()`, `trace_graph_return()`, `trace_graph_thresh_return()`; per-open formatter state `struct fgraph_data`; tracer descriptor `graph_trace`; tracefs control `max_graph_depth`.
- Configuration details: trace options in `trace_opts` cover CPU/proc/duration/IRQ/tail/args/retval/retaddr/sleep-time output. Runtime global counters `ftrace_graph_skip_irqs` and `fgraph_no_sleep_time` are adjusted when flags change. Optional event types include `TRACE_GRAPH_RETADDR_ENT`.
- Dependencies: function graph core (`struct fgraph_ops`, per-task return stack data), ring buffer tracing, trace output helpers, optional function-arg access API, optional retval/retaddr support, and tracefs for `max_graph_depth`.
- Integration role: this is both the producer of graph trace events and the specialized consumer/formatter for those events. It registers custom event types and a tracer named `"function_graph"` that sits on top of ftrace graph callbacks.
- Risks: formatting logic is stateful and partially speculative. Leaf detection peeks ahead in the ring buffer and caches state if seq output overflows; mismatches between entry and return events are tolerated but affect output comments/tails. IRQ hiding relies on address-range heuristics around `__irqentry_text_*`.
- Study notes: producer path and print path are equally important here. For runtime semantics, focus on `graph_entry()`/`trace_graph_return()`. For output semantics, focus on `print_graph_entry*()`, `print_graph_return()`, and the per-CPU `fgraph_cpu_data` bookkeeping that reconstructs nesting and task switches.
