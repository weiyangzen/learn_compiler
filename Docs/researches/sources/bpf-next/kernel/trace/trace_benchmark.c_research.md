# Research: sources/bpf-next/kernel/trace/trace_benchmark.c

Source group: `group-003947-b6be74a3e82c`
Grouped report: `Docs/researches/groups/group-003947-b6be74a3e82c_research.md`

## `sources/bpf-next/kernel/trace/trace_benchmark.c`
- Purpose: implements a self-benchmarking tracepoint producer that continuously measures the cost of writing its own `benchmark_event` tracepoint and reports rolling statistics through that same event.
- Important symbols/configuration: global accumulators `bm_total`, `bm_totalsq`, `bm_first`, `bm_last`, `bm_max`, `bm_min`, `bm_avg`, `bm_std`, `bm_stddev`, and `bm_cnt`; `trace_do_benchmark()` performs the timed tracepoint write; `benchmark_event_kthread()` runs the loop; `trace_benchmark_reg()` / `trace_benchmark_unreg()` are enable/disable hooks. `early_initcall(ok_to_run_trace_benchmark)` gates startup so kernel-command-line activation is rejected until late enough.
- Dependencies: uses `trace_clock_local()` for timestamps, `trace_benchmark_event_enabled()` from generated tracepoint code, `tracing_is_on()`, kthread APIs, IRQ disable/enable, and `cond_resched_tasks_rcu_qs()` to avoid blocking `synchronize_rcu_tasks()`.
- Integration role: the file is bound to the tracepoint definition in `trace_benchmark.h` through `TRACE_EVENT_FN`, which calls `trace_benchmark_reg/unreg` when the event is enabled or disabled. It is a diagnostic workload for tracing overhead, not general tracing infrastructure.
- Risks and study notes: statistics freeze once `bm_cnt > UINT_MAX` to avoid overflow in the arithmetic. `bm_totalsq += delta * delta` can still be large, so the code relies on practical delta sizes. The square-root approximation uses a bounded Newton iteration. State is global and unsynchronized beyond the single benchmark thread assumption.
