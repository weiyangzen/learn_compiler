# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/other.json

Source group: `group-004490-81e953d24213`
Grouped report: `Docs/researches/groups/group-004490-81e953d24213_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/other.json`
- Purpose: small miscellaneous event table for privilege-level cycle accounting and split/UC lock duration.
- Important symbols/config: `CPL_CYCLES.RING0`, `CPL_CYCLES.RING0_TRANS`, `CPL_CYCLES.RING123`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`; `CounterMask` and `EdgeDetect` appear on the transition event.
- Dependencies: standard PMU event fields only; these events complement, rather than define, the larger Topdown stack.
- Integration role: provides base signals for OS/kernel time characterization and lock-path diagnostics; `ring0` style cycle events align conceptually with kernel-utilization metrics elsewhere.
- Risks: tiny file with narrow scope, so missing platform support has outsized impact on any feature depending on it; lock-duration semantics are specialized and easy to overinterpret without corroborating events.
- Study notes: this is the “misc plumbing” table, not a broad taxonomy; it fills gaps that do not fit memory or pipeline categories.
