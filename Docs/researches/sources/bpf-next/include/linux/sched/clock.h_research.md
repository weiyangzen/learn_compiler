# Research: sources/bpf-next/include/linux/sched/clock.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/clock.h`
Purpose: public scheduler clock interface above raw arch clock sources. It exposes unstable `sched_clock()` plus higher-level per-CPU/local clock helpers and stable/unstable mode hooks.
Key symbols: `sched_clock()`, `sched_clock_noinstr()`, `running_clock()`, `sched_clock_cpu()`, `cpu_clock()`, `local_clock()`, stability helpers, and IRQ-time opt-in APIs.
Integration / risks / study notes: the header explicitly warns that raw `sched_clock()` is not guaranteed monotonic or cross-CPU bounded; callers should prefer the wrapped interfaces. Semantics differ sharply under `CONFIG_HAVE_UNSTABLE_SCHED_CLOCK`, so timing-sensitive code must choose helpers intentionally.
