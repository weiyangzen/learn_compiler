# Research: sources/bcc/tools/pidpersec.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/pidpersec.py`
Purpose: counts process creations per second using `sched_fork`. Important symbols: enum index `S_COUNT`, `BPF_ARRAY(stats, u64, S_MAXSTAT)`, helper `stats_increment()`, probe `do_count()`, and user-side clear-after-print loop. Dependencies/integration: one of the simplest BCC counter examples; uses array map instead of hash for fixed stat slots. Risks/study notes: counter is system-wide only, keyed nowhere else; `sched_fork` semantics are kernel-internal rather than syscall-visible.
