# Research: sources/bpf-next/tools/include/perf/arm_pmuv3.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/perf/arm_pmuv3.h`
- Purpose: architecture header for ARMv8 PMUv3 perf event encodings, register-field masks, and helper switch macros.
- Important symbols: large event ID table (`ARMV8_PMUV3_PERFCTR_*`, `ARMV8_SPE_*`, `ARMV8_AMU_*`, `ARMV8_MTE_*`), PMCR/OVSR/EVTYPE/USERENR masks, `PMEVN_CASE`, `PMEVN_SWITCH`.
- Dependencies: `<assert.h>`, `<asm/bug.h>` for `WARN`, plus bit macros such as `GENMASK`/`BIT`.
- Integration role: shared constant source for perf tooling and low-level PMU programming/disassembly paths.
- Risks/study notes: `PMEVN_SWITCH` only enumerates indices `0..30`; callers passing `31` hit the warning/assert path, which is important given `ARMV8_PMU_MAX_COUNTERS` is 32 and the cycle counter is often handled separately.
