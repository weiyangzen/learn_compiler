# Research: sources/bpf-next/drivers/cpuidle/governors/teo.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/governors/teo.c`
- Purpose: Timer Events Oriented governor that models wakeup patterns with “hits” and “intercepts” per residency bin, favoring timer-driven decisions while avoiding unnecessary sleep-length lookups when shallow decisions are obvious.
- Important symbols/config: `struct teo_cpu` stores per-bin metrics plus tick-related counters; `teo_update()` decays and updates metrics after wakeup; `teo_select()` uses intercept/hit sums, latency constraints, and optional sleep-length lookup to pick a state and tick policy.
- Dependencies: tick/nohz, cpuidle QoS and stats, `gov.h` thresholds.
- Integration role: modern generic governor with rating 19, typically competing with menu.
- Risks/study notes: the logic is subtle but internally well-commented; bin boundaries are derived from driver-provided target residencies, so driver metadata quality directly affects governor behavior.
