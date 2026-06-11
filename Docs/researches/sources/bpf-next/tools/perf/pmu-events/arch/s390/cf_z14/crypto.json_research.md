# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z14/crypto.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z14/crypto.json`
Purpose: z14 crypto usage counters for PRNG, SHA, DEA, and AES. Important symbols remain function count, busy cycle, blocked function, and blocked cycle groups under `CPU-M-CF`. Integration is hardware-accelerator profiling. Risks/study notes: this file does not yet include ECC; that shows up in later `crypto6` generations.
