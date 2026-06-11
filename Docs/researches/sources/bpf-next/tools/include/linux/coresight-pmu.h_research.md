# Research: sources/bpf-next/tools/include/linux/coresight-pmu.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/coresight-pmu.h`
Purpose: constants for CoreSight ETM PMU naming, legacy trace-ID mapping, and AUX hardware-ID field layout. Important symbols: `CORESIGHT_ETM_PMU_NAME`, `CORESIGHT_LEGACY_CPU_TRACE_ID`, `CS_AUX_HW_ID_*_MASK`, and major/minor version constants. Dependencies/integration: depends on `linux/bits.h` for `GENMASK_ULL`; used by perf-side decoders that interpret `PERF_RECORD_AUX_OUTPUT_HW_ID`. Risk/study note: payload bit layout is versioned, so producer/consumer drift is a compatibility hazard.
