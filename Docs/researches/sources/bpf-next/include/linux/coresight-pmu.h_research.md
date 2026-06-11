# Research: sources/bpf-next/include/linux/coresight-pmu.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/coresight-pmu.h`
Purpose: small header for CoreSight ETM PMU naming, legacy trace-ID mapping, and PERF AUX output hardware-ID bit layout.

- Important symbols: `CORESIGHT_ETM_PMU_NAME`, `CORESIGHT_LEGACY_CPU_TRACE_ID(cpu)`, and bit masks/version fields for `PERF_RECORD_AUX_OUTPUT_HW_ID`.
- Dependencies: bit helpers.
- Integration role: perf/CoreSight tooling code uses this shared encoding to map AUX records to trace IDs and sink IDs.
- Risks: hardware-ID layout is versioned; comments distinguish major/minor compatibility. Legacy trace-ID mapping must be preserved for backward compatibility.
- Study notes: this header is mostly contract documentation encoded as masks/macros.
