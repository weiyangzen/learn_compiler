# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z10/crypto.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z10/crypto.json`
Purpose: z10 crypto-coprocessor usage counters under `CPU-M-CF`. Important symbols track function counts, busy cycles, blocked function counts, and blocked cycles for PRNG, SHA, DEA, and AES engines. Integration role is accelerator utilization profiling on older IBM Z hardware. Risks/study notes: “blocked” means cross-CPU contention on shared crypto engines, a crucial interpretation detail for performance analysis.
