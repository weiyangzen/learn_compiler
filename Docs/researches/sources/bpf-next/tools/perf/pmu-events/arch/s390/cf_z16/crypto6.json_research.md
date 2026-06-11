# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/crypto6.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/crypto6.json`
Purpose: z16 sixth-generation CPU-measurement crypto counters, including ECC alongside PRNG/SHA/DEA/AES. Important symbols remain grouped as function counts, active cycles, blocked counts, and blocked cycles. Integration is CPU-side accelerator accounting, distinct from the much more granular `PAI-CRYPTO` unit. Risks/study notes: there are now two crypto observability layers on z16, so analysts must distinguish `CPU-M-CF` aggregates from `PAI-CRYPTO` function-level counters.
