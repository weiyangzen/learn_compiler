# Research: sources/bpf-next/include/linux/cookie.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/cookie.h`
Purpose: scalable per-CPU generic cookie generator producing mostly forward-increasing unique `u64` values with recursion handling.

- Important symbols: `struct pcpu_gen_cookie`, `struct gen_cookie`, `COOKIE_LOCAL_BATCH`, `DEFINE_COOKIE(name)`, `gen_cookie_next()`.
- Dependencies: per-CPU data, `local_t`, atomics, SMP config.
- Integration role: consumers define a cookie generator instance and use `gen_cookie_next()` to obtain IDs with reduced global contention.
- Risks: recursion takes a reverse sequence via `reverse_last`, so monotonicity is not absolute under nested generation. SMP batching means local values are reserved in chunks.
- Study notes: the fast path is per-CPU cached; only batch rollover or recursion touches global atomics.
