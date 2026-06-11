# Research: sources/bpf-next/kernel/trace/trace_selftest.c

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_selftest.c`
Purpose: large in-kernel selftest suite for tracing subsystems, covering buffer sanity, dynamic ftrace ops/filtering, recursion behavior, save-regs handling, function-graph storage, irq/preempt/wakeup tracers, and assorted startup tests.

Important symbols/configuration: `trace_test_buffer*()` validates ring-buffer contents; `trace_selftest_startup_function()` and `trace_selftest_startup_function_graph()` exercise tracer startup; `CONFIG_DYNAMIC_FTRACE` gates dynamic filter/op tests; `CONFIG_FUNCTION_GRAPH_TRACER` gates graph storage tests; `CONFIG_IRQSOFF_TRACER`, `CONFIG_PREEMPT_TRACER`, `CONFIG_SCHED_TRACER`, and `CONFIG_BRANCH_TRACER` gate tracer-specific startup checks.

Dependencies/integration: deeply tied to ftrace APIs (`register_ftrace_function`, graph ops, direct calls), tracing core start/stop/reset, and the helper functions defined in `trace_selftest_dynamic.c` (`DYN_FTRACE_TEST_NAME*`). Included into `trace.c` rather than built standalone.

Risks: tests manipulate global tracing state (`ftrace_enabled`, filters, graph hooks, tracing on/off). Failure paths often call `ftrace_kill()` or `ftrace_graph_stop()`, so these are invasive boot/runtime diagnostics. Several tests depend on timing/sleep and may be architecture-sensitive.

Study notes: best read by feature area, not top-to-bottom. The dynamic ftrace ops tests show intended semantics for filter composition and recursion flags.
