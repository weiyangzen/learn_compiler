# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z15/crypto6.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z15/crypto6.json`
Purpose: z15 crypto counter table expanded beyond classic AES/SHA/DEA/PRNG to include ECC. Important symbols keep the prior function/cycle/blocked groups and add `ECC_FUNCTION_COUNT`, `ECC_CYCLES_COUNT`, and corresponding blocked counters. Integration is accelerator observability for the sixth crypto facility generation. Risks/study notes: the filename change from `crypto.json` to `crypto6.json` signals a schema/content evolution consumers must account for.
