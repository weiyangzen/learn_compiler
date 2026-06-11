# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/other.json

Source group: `group-004498-5d7a2848e70c`
Grouped report: `Docs/researches/groups/group-004498-5d7a2848e70c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/other.json`
- Purpose: small miscellaneous Ivytown event file covering privilege-level cycle accounting and split/UC lock duration.
- Important symbols/configuration: `CPL_CYCLES.RING0`, `RING0_TRANS`, `RING123`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` are the only exposed events here.
- Dependencies: kernel-vs-user utilization metrics or lock-path diagnostics can consume these names; some power/OS metrics in the metrics file also depend on privilege-separated clocks via other clock events.
- Integration role: fills semantic gaps not covered by frontend/cache/memory/FP files, particularly OS mode residency and split-lock timing.
- Risks: `RING0_TRANS` is edge-detected interval counting, not raw time; it should not be compared directly with `RING0` or `RING123` cycle counters without normalization.
- Study notes: despite its size, this file matters because privilege-level and split-lock behavior often explain anomalies seen elsewhere in the PMU stack.
