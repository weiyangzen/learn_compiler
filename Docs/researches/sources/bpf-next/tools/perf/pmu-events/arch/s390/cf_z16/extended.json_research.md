# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/extended.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/extended.json`
Purpose: z16 extended `CPU-M-CF` table with a redesigned cache-source taxonomy and added accelerator-related counters. Important symbols include `DTLB2_*`, `ITLB2_*`, `L1C_TLB2_MISSES`, many `DCW_*`/`ICW_*`/`IDCW_*` source events, transaction abort/completion events, deflate counters, `SORTL`, and `NNPA_*` lock/invocation counters. Integration role is raw event supply for the guarded z16 transaction metrics and for broader z16 feature profiling. Risks/study notes: naming changed substantially from z14/z15, so metric translations are not obvious without reading this file.
