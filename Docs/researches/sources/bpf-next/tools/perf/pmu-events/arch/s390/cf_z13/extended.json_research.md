# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z13/extended.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z13/extended.json`
Purpose: z13’s large extended table for TLB activity, transactional execution, and very detailed cache-line source topology. Important symbols include `DTLB1_*`, `ITLB1_*`, `TLB2_*`, `TX_*`, `L1C_TLB1_MISSES`, and many `L1D_*`/`L1I_*` source-location events spanning chip, node, drawer, and memory. Integration role is to provide the raw events consumed by `transaction.json` metrics. Risks/study notes: the file is dense and naming-heavy; study is easiest by grouping events into TLB, transaction, and source-topology families.
