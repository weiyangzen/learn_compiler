# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/floating-point.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/floating-point.json`
- Purpose: Bonnell floating-point and SIMD event catalog.
- Important symbols/configuration: x87, FP assist, SIMD assist, retired SIMD instruction classes, saturated arithmetic, and SIMD/x87 uop execution families. A recurring suffix split appears: `.S` for executed/speculative counts and `.AR` for retired/at-retirement variants. Some entries carry `PEBS`.
- Dependencies: depends on perf recognizing PEBS-capable events where `PEBS` is present; otherwise standard event-code/umask parsing.
- Integration role: makes Bonnell’s FP/SIMD-specific performance counters visible to perf with semantic names rather than raw encodings.
- Risks: `.S` vs `.AR` naming is easy to misread; execution and retirement events are not interchangeable. Some families count instructions, others micro-ops, and others assists.
- Study notes: the consistent taxonomy is the main value here: assists, retired instruction classes, executed uops, retired uops, and x87 computational ops.
