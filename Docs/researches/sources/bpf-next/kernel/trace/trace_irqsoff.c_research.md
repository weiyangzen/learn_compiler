# Research: sources/bpf-next/kernel/trace/trace_irqsoff.c

Source group: `group-003951-4572d2aff0f3`
Grouped report: `Docs/researches/groups/group-003951-4572d2aff0f3_research.md`

## `sources/bpf-next/kernel/trace/trace_irqsoff.c`
Purpose: implements latency tracers for `irqsoff`, `preemptoff`, and combined `preemptirqsoff`, measuring longest critical sections while IRQs or preemption stay disabled.

Important symbols/configuration: `irqsoff_trace`, `tracer_enabled`, per-CPU `tracing_cpu`, `max_trace_lock`, `max_sequence`, `trace_type`, `start_critical_timing()`, `stop_critical_timing()`, `check_critical_timing()`, and tracer descriptors `irqsoff_tracer`, `preemptoff_tracer`, `preemptirqsoff_tracer`. Behavior is heavily gated by `CONFIG_IRQSOFF_TRACER`, `CONFIG_PREEMPT_TRACER`, `CONFIG_FUNCTION_TRACER`, and `CONFIG_FUNCTION_GRAPH_TRACER`.

Dependencies: core tracing APIs from `trace.h`, ftrace function and graph tracing, `trace/events/preemptirq.h`, kallsyms, kprobes annotations (`NOKPROBE_SYMBOL`), and per-CPU / spinlock primitives.

Integration role: hooks low-level preempt/IRQ on/off transitions via exported `start_critical_timings()`, `stop_critical_timings()`, `tracer_hardirqs_on/off()`, and `tracer_preempt_on/off()`. It registers tracer types at `core_initcall`, manages trace flags, and optionally switches between normal function tracing and function-graph output.

Risks: heavy reliance on recursion suppression via `data->disabled` and `tracing_cpu`; incorrect sequencing would self-trace or corrupt max-latency capture. `max_sequence` is used to discard disturbed measurements, so concurrent maxima can be intentionally skipped. Graph mode is restricted to the global instance.

Study notes: `report_latency()` chooses threshold-vs-max policy; `func_prolog_dec()` is the common fast-path gate; `__irqsoff_tracer_init()` forces overwrite/latency/pause flags; the “max latency” path captures both function and stack context before updating `tr->max_latency`.
