# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/other.json

Source group: `group-004497-e324b01994a1`
Grouped report: `Docs/researches/groups/group-004497-e324b01994a1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/other.json`
- Purpose: small Ivy Bridge miscellaneous event file for privilege-level cycle accounting and lock-duration tracking.
- Important symbols/config: `CPL_CYCLES.RING0`, `CPL_CYCLES.RING123`, and `CPL_CYCLES.RING0_TRANS` expose privilege-mode residency/transition behavior; `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` tracks cache lock duration due to split or uncacheable locks.
- Dependencies: the lock-cycle event complements similar lock/cache-pathology events in other files, while the CPL events can feed OS/user split analysis and kernel CPI-style metrics.
- Integration role: catches miscellaneous but operationally important events that do not fit cleanly into cache/frontend/fp/memory catalogs.
- Risks: the file is tiny, so semantics rest almost entirely on event naming and brief descriptions. `RING123` is a combined non-kernel bucket, not a true per-ring breakdown.
- Study notes: this is mainly a support file for mode attribution and lock-pathology observation. The `CPL_CYCLES` pair is the cleanest visible source for user-vs-kernel cycle partitioning in this subset.
