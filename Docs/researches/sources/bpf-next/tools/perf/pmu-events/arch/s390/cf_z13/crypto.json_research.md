# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z13/crypto.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z13/crypto.json`
Purpose: z13 crypto engine usage counters for PRNG, SHA, DEA, and AES. Important symbols mirror z10: function counts, busy cycles, blocked counts, and blocked cycles. Integration remains accelerator contention/throughput profiling. Risks/study notes: because names are stable across generations, studies can compare generations, but only within the visible common subset.
