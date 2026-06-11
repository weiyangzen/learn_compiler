# Research: sources/bpf-next/drivers/cpuidle/governors/ladder.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/governors/ladder.c`
- Purpose: Classic promotion/demotion governor using recent residency history and fixed counters to climb or descend an idle-state ladder.
- Important symbols/config: per-CPU `ladder_devices`; per-state thresholds with `PROMOTION_COUNT` and `DEMOTION_COUNT`; `ladder_select_state()` uses last residency minus exit latency to decide moves.
- Dependencies: cpuidle latency QoS, state disable flags, last-state tracking.
- Integration role: simple heuristic alternative to timer-heavy governors; on init its rating is raised when `NO_HZ` is unavailable.
- Risks/study notes: promotion/demotion thresholds are static and shallowly tied to exit latencies, so it is predictable but less adaptive than menu/TEO; polling state at index 0 is specially skipped when flagged.
