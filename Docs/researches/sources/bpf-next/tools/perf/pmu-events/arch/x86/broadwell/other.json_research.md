# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/other.json

Source group: `group-004466-cb64872b90ae`
Grouped report: `Docs/researches/groups/group-004466-cb64872b90ae_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/other.json`
- Purpose: small supplemental event set for privilege-level cycles and lock-duration behavior that does not fit the bigger category files.
- Important symbols/configuration: `CPL_CYCLES.RING0`, `CPL_CYCLES.RING0_TRANS`, `CPL_CYCLES.RING123`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`. `RING0_TRANS` adds `CounterMask=1` and `EdgeDetect=1`, so it counts transitions rather than residency.
- Dependencies: Broadwell core PMU event encodings; no extra MSR programming is visible here.
- Integration role: fills gaps for OS/kernel versus user-mode time attribution and for diagnosing split-lock or uncacheable-lock penalties.
- Risks: `CPL_CYCLES` events can be misread as elapsed time rather than unhalted-cycle residency, and transition-count semantics differ from duration-count semantics. Split-lock counts describe pathological lock behavior but do not localize the offending instruction on their own.
- Study notes: this file is a good reminder that some perf events are mode/accounting aids, not microarchitectural bottleneck counters.
