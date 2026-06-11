# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z14/extended.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z14/extended.json`
Purpose: z14 extended event table with TLB2-centric naming, transactional execution, source-topology counters, decimal execution slots, deflate-related counters, and last-host translation tracking. Important symbols include `DTLB2_*`, `ITLB2_*`, `L1C_TLB2_MISSES`, `TX_*`, `BCD_DFP_EXECUTION_SLOTS`, `VX_BCD_EXECUTION_SLOTS`, `DECIMAL_INSTRUCTIONS`, and `LAST_HOST_TRANSLATIONS`. Integration role is both raw PMU exposure and backing data for z14 transaction metrics. Risks/study notes: compared with z13, the TLB model shifts from `*1_*` to `*2_*`, so metric portability is generation-specific.
