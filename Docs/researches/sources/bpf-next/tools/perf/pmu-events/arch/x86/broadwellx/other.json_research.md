# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/other.json

Source group: `group-004470-8a529cd73520`
Grouped report: `Docs/researches/groups/group-004470-8a529cd73520_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/other.json`
Purpose: Small miscellaneous event table for privilege-level cycle accounting and lock-duration behavior not covered in the other thematic files.

Important symbols/configuration:
- Privilege events: `CPL_CYCLES.RING0`, `CPL_CYCLES.RING0_TRANS`, `CPL_CYCLES.RING123`.
- Lock penalty event: `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`.
- Includes `CounterMask` and `EdgeDetect` for ring transition counting.

Dependencies:
- Kernel/user utilization metrics in `bdx-metrics.json` can be correlated with these raw signals, though the shown metrics mostly use architected `:k` modifiers rather than these exact events.

Integration role:
- Provides supplemental observability for OS activity and very expensive UC/split-lock conditions.
- Complements cache-lock events in `cache.json`.

Risks:
- Small file, but the lock event describes severe serialization/penalty behavior; it is easy to ignore despite being diagnostically high-value.
- Ring transition counts are intervals/transitions, not time percentages.

Study notes:
- Treat this as the “misc low-level diagnostics” bucket for privileged execution and pathological locking behavior.
