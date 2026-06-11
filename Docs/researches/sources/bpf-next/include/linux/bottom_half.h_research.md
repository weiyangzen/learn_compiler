# Research: sources/bpf-next/include/linux/bottom_half.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bottom_half.h`
- Purpose: minimal API for disabling/enabling bottom halves (softirq processing) with optional tracing/RT-specific implementations.
- Important symbols:
  - `__local_bh_disable_ip()` either calls an external implementation (`CONFIG_PREEMPT_RT` or `CONFIG_TRACE_IRQFLAGS`) or just bumps `preempt_count`.
  - `local_bh_disable()`, `local_bh_enable_ip()`, `local_bh_enable()` are the public inline wrappers.
  - `local_bh_blocked()` is only meaningful on `CONFIG_PREEMPT_RT`.
- Configuration/state:
  - Behavior changes materially under `CONFIG_PREEMPT_RT` and `CONFIG_TRACE_IRQFLAGS`.
  - Uses `SOFTIRQ_DISABLE_OFFSET` in preempt-count accounting.
- Dependencies: instruction-pointer capture (`_THIS_IP_`), preemption APIs, barriers, and out-of-line enable/disable implementations.
- Integration role: common low-level synchronization primitive used by networking and other softirq-adjacent code.
- Risks:
  - The non-RT fast path is intentionally minimal; correctness depends on callers matching disable/enable counts.
  - `local_bh_blocked()` is a stub on non-RT, so code must not rely on it generically.
- Study notes: this file is interface glue; real semantics live in preemption/softirq core code.
