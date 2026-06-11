# Research: sources/bpf-next/kernel/trace/trace_osnoise.c

Source group: `group-003951-4572d2aff0f3`
Grouped report: `Docs/researches/groups/group-003951-4572d2aff0f3_research.md`

## `sources/bpf-next/kernel/trace/trace_osnoise.c`
Purpose: implements the `osnoise` tracer and optional `timerlat` tracer, measuring runtime lost to interrupts/softirqs/threads and timer wakeup latency, with tracefs controls, per-CPU threads, and event hooks.

Important symbols/configuration: instance registry `osnoise_instances`; per-CPU runtime state `per_cpu_osnoise_var` and `per_cpu_timerlat_var`; global config `osnoise_data`; option bits in `osnoise_options`; core sampling paths `run_osnoise()`, `timerlat_irq()`, `timerlat_main()`, and event hooks for IRQ, softirq, sched switch, and migration. Major config gates are `CONFIG_TIMERLAT_TRACER`, `CONFIG_PREEMPT_RT`, `CONFIG_STACKTRACE`, and `CONFIG_HOTPLUG_CPU`.

Dependencies: kthreads, hrtimers, sched/irq/softirq tracepoints, tracefs, cpumasks, ring-buffer tracing APIs, `trace/events/osnoise.h`, and architecture-specific IRQ vector hooks when present.

Integration role: registers tracers `osnoise` and `timerlat`, creates tracefs control files under `osnoise/`, manages background sampling threads or user-thread mode (`timerlat_fd`), records custom trace records plus tracepoints, updates `tr->max_latency`, and can stop tracing or panic on configured thresholds.

Risks: concurrency is central. The code carefully uses `int_counter`, barriers, RCU lists, CPU hotplug hooks, and interface locks to avoid inconsistent timestamps and lifetime issues. Negative durations are treated as taint-worthy evidence of races. User-space timerlat mode is fragile around CPU migration and deliberately stops tracing on violations. Many behaviors depend on whether workload threads are kernel threads or user threads.

Study notes: `get_int_safe_duration()` / `set_int_safe_time()` are the core accounting trick; “noise” is accumulated only when sample gaps exceed threshold; `osnoise_workload_start/stop()` centralize hook and thread lifecycle; timerlat measures both IRQ-context and thread-context latency and optionally dumps saved stack traces above `print_stack`.
