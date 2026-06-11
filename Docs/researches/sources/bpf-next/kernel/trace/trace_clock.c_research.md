# Research: sources/bpf-next/kernel/trace/trace_clock.c

Source group: `group-003947-b6be74a3e82c`
Grouped report: `Docs/researches/groups/group-003947-b6be74a3e82c_research.md`

## `sources/bpf-next/kernel/trace/trace_clock.c`
- Purpose: provides several trace clock implementations with different coherence/overhead tradeoffs.
- Important symbols/configuration: `trace_clock_local()` uses `sched_clock()` under `preempt_disable_notrace()`; `trace_clock()` uses `local_clock()`; `trace_clock_jiffies()` uses `jiffies_64`; `trace_clock_global()` enforces cross-CPU monotonicity with `trace_clock_struct.prev_time` plus a trylocked `arch_spinlock_t`; `trace_clock_counter()` is a strict-order atomic counter.
- Dependencies: scheduler clock APIs, IRQ/preemption control, hardirq/NMI detection, percpu scheduling state, and generic atomics.
- Integration role: this is the timing backend used by tracers and trace events; callers choose a clock depending on the precision/global-ordering requirements configured elsewhere.
- Risks and study notes: the comments describe the intended tradeoffs clearly and are part of the API contract. `trace_clock_global()` may skip updating `prev_time` in NMI or trylock-failure cases, so it preserves local monotonicity but not strict serialization of simultaneous events. `trace_clock_jiffies()` intentionally tolerates 32-bit race windows.
