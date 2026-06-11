# Research: sources/bpf-next/kernel/trace/trace_preemptirq.c

Source group: `group-003951-4572d2aff0f3`
Grouped report: `Docs/researches/groups/group-003951-4572d2aff0f3_research.md`

## `sources/bpf-next/kernel/trace/trace_preemptirq.c`
Purpose: emits preempt/IRQ toggle tracepoints and bridges those transitions into the irqsoff/preemptoff tracer callbacks.

Important symbols/configuration: the `trace(point, args)` macro handles RCU/idle differences across architectures; per-CPU `tracing_irq_cpu` suppresses redundant IRQ-off tracing; exported functions include `trace_hardirqs_on_prepare()`, `trace_hardirqs_on()`, `trace_hardirqs_off_finish()`, `trace_hardirqs_off()`, `trace_preempt_on()`, and `trace_preempt_off()`. Gated by `CONFIG_TRACE_IRQFLAGS` and `CONFIG_TRACE_PREEMPT_TOGGLE`.

Dependencies: `trace/events/preemptirq.h`, lockdep hardirq APIs, hardirq/NMI helpers, and tracer callbacks declared elsewhere (`tracer_hardirqs_on/off`, `tracer_preempt_on/off`).

Integration role: sits at the boundary between low-level IRQ/preempt state transitions and the trace subsystem, ensuring tracepoints and irqsoff-style latency tracers observe state changes with correct RCU/lockdep ordering.

Risks: ordering is subtle. The `_prepare`/`_finish` variants exist specifically for low-level entry paths where RCU and lockdep staging matter. NMI contexts are excluded on older architectures because the fallback path is not NMI-safe.

Study notes: `tracing_irq_cpu` tracks current traced IRQ-disabled state per CPU; the macroized tracepoint invocation can temporarily enter/exit RCU watching for idle tasks.
