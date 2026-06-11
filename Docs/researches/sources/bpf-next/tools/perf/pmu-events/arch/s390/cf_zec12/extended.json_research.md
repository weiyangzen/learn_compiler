# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_zec12/extended.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_zec12/extended.json`
- Purpose and symbols: zEC12 extended events add TLB counters, cache-source attribution across L2/L3/L4 and intervention states, plus transactional execution counters `TX_NC_TEND`, `TX_C_TEND`, `TX_NC_TABORT`, `TX_C_TABORT_*`.
- Dependencies and integration: `transaction.json` depends directly on these `TX_*` symbols. The rest of the file enriches source-attribution analysis for L1 misses via detailed `L1D_*` and `L1I_*` source counters.
- Risks and study notes: This file introduces transaction support on zEC12 in a raw-event form, but only the dedicated metric file uses a small subset. The numerous `_IV` counters distinguish intervention paths, which is critical when reading cache-source totals because plain and `_IV` variants are separate events.
