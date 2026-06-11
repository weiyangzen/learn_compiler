# Research: sources/bpf-next/kernel/trace/trace_functions.c

Source group: `group-003950-7822989371c9`
Grouped report: `Docs/researches/groups/group-003950-7822989371c9_research.md`

## `sources/bpf-next/kernel/trace/trace_functions.c`
Purpose: implements the classic ring-buffer function tracer plus dynamic-ftrace function-trigger commands such as `traceon`, `traceoff`, `stacktrace`, `dump`, and `cpudump`.

- Important symbols: allocation/setup helpers `ftrace_allocate_ftrace_ops()`, `ftrace_create_function_files()`; tracer init/reset `function_trace_init()` / `function_trace_reset()`; core callbacks `function_trace_call()`, `function_args_trace_call()`, `function_stack_trace_call()`, `function_no_repeats_trace_call()`, `function_stack_no_repeats_trace_call()`; option table `func_opts`; registered tracer `function_trace`.
- Configuration details: option bits are `TRACE_FUNC_OPT_STACK`, `TRACE_FUNC_OPT_NO_REPEATS`, `TRACE_FUNC_OPT_ARGS`; selected callback comes from `select_trace_function()`. Dynamic ftrace command objects are `ftrace_traceon_cmd`, `ftrace_traceoff_cmd`, `ftrace_stacktrace_cmd`, `ftrace_dump_cmd`, `ftrace_cpudump_cmd`.
- Dependencies: ftrace core (`struct ftrace_ops`, recursion protection, graph retaddr recovery), trace array/ring buffer helpers from `trace.h`, optional function-arg support, optional dynamic ftrace command registration, and per-cpu repeat tracking.
- Integration role: provides the `"function"` tracer implementation for trace arrays and also plugs trigger-like behaviors into function filters through the ftrace command registry, separate from event triggers.
- Risks: callback swapping while active relies on unregister/register ordering; repeat suppression is intentionally best-effort under interrupts; stack tracing paths use manual irq disabling and per-cpu recursion/disabled state instead of generic recursion helpers. Counted probe actions rely on per-IP mutable mapper state.
- Study notes: separate “function tracer as current tracer” from “dynamic ftrace commands attached to filtered functions.” The first uses `register_ftrace_function(tr->ops)`; the second uses `register_ftrace_function_probe()` via command callbacks and is only compiled under `CONFIG_DYNAMIC_FTRACE`.
