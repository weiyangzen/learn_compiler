# Research: sources/bpf-next/drivers/cpufreq/cpufreq_stats.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq_stats.c`
- Purpose: per-policy statistics collection and sysfs reporting for transition count, time-in-state, reset, and transition matrix.
- Important symbols: `struct cpufreq_stats`, `cpufreq_stats_create_table()`, `cpufreq_stats_record_transition()`, `cpufreq_stats_free_table()`, sysfs attrs `total_trans`, `time_in_state`, `reset`, `trans_table`.
- Data model: allocates `time_in_state`, `freq_table`, and `trans_table` in one block; indexes frequencies by current policy freq table; records deltas using `local_clock()`.
- Dependencies: called by cpufreq core on policy bring-up/teardown and every post-transition.
- Integration role: optional observability layer attached to `policy->stats`, exposed under a `stats` sysfs group.
- Risks: reset is intentionally deferred via `reset_pending/reset_time` to avoid races with transition recording, using memory barriers. Transition tables can exceed `PAGE_SIZE`, in which case reporting is disabled with `-EFBIG`.
- Study notes: if stats seem inconsistent, first check whether current frequency exists in the policy freq table and whether reset is pending.
