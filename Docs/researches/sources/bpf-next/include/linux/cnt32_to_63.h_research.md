# Research: sources/bpf-next/include/linux/cnt32_to_63.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/cnt32_to_63.h`
- Purpose: macro-based algorithm for extending a frequently sampled 32-bit monotonically increasing hardware counter to a lock-free 63-bit software value.
- Important symbols/configuration: `union cnt32_to_63` shapes endian-correct hi/lo access; `cnt32_to_63(cnt_lo)` maintains a static high word synchronized using the top bit of the sampled low word, with `smp_rmb()` and wrap detection.
- Dependencies: compiler/types/byteorder plus atomicity assumptions about word-sized stores.
- Integration role: intended for sched-clock/timecounter-like code that needs a non-wrapping monotonic value from a short hardware counter without locks.
- Risks: the header comment lists strict correctness requirements: must be called at least every half period, must not be delayed too long, and must read the live counter expression directly rather than a cached variable. Violating these breaks monotonicity.
- Study notes: this is one of the rare macro APIs where the comment is part of the contract. The returned top bit is garbage unless later arithmetic naturally discards it.
