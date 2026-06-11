# Research: sources/bpf-next/kernel/trace/preemptirq_delay_test.c

Source group: `group-003944-749dc40fd0b8`
Grouped report: `Docs/researches/groups/group-003944-749dc40fd0b8_research.md`

## `sources/bpf-next/kernel/trace/preemptirq_delay_test.c`
- Purpose: self-test module for latency tracers; creates controlled IRQ-disabled or preemption-disabled stalls and optionally exposes a sysfs trigger to rerun the test.
- Important configuration: module params `delay` (microseconds), `test_mode` (`irq`, `preempt`, `alternate`), `burst_size`, and `cpu_affinity`. Init also runs one test automatically before creating sysfs.
- Key symbols: `busy_wait()` spins on `trace_clock_local()` until `delay * 1000` ns elapses; `irqoff_test()` and `preemptoff_test()` wrap that wait inside `local_irq_save/restore` or `preempt_disable/enable`; `DECLARE_TESTFN()` emits 10 distinct wrappers to generate distinct backtraces.
- Integration role: `preemptirq_delay_run()` is the kthread body, optionally pins itself with `set_cpus_allowed_ptr()`, runs up to `MIN(burst_size, NR_TEST_FUNCS)` test functions, signals `done`, then idles until `kthread_stop()`. Sysfs attribute `trigger` calls `preemptirq_run_test()`.
- Dependencies: tracing clock, kthreads, completions, sysfs/kobject API, CPU mask helpers, preemption/IRQ primitives.
- Risks/study notes: `execute_preemptirqtest()` silently ignores unknown `test_mode`; busy-spin under IRQ/preempt disable intentionally perturbs the system; `cpu_affinity` failure only logs; the 10 wrappers exist purely to diversify trace signatures.
