# Research: sources/bpf-next/include/linux/hrtimer_defs.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hrtimer_defs.h`
- Purpose: internal structural definitions for hrtimer clock bases and per-CPU timer bases.
- Important symbols: alignment macro `__hrtimer_clock_base_align`, `struct hrtimer_clock_base`, `enum hrtimer_base_type`, and `struct hrtimer_cpu_base` with lock, active base mask, high-res/deferred-rearm bookkeeping, next-expiry pointers, and the array of clock bases.
- Dependencies/integration: uses `ktime`, timerqueue, seqlock, per-CPU call-single data, and optional RT/high-res fields.
- Risks: these are hot-path scheduler/timekeeping structures; cacheline alignment and field semantics matter. Cross-CPU enqueue/dequeue correctness depends on the base metadata being kept coherent.
- Study notes: `hrtimer_cpu_base` shows how one CPU tracks multiple logical clocks and both hard and soft next-expiry state.
