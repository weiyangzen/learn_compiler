# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_zec12/transaction.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_zec12/transaction.json`
- Purpose and symbols: Minimal metric file defining a single `transaction` metric as the sum of completed and aborted constrained/non-constrained transactional events.
- Dependencies and integration: It depends entirely on `TX_C_TEND`, `TX_NC_TEND`, `TX_NC_TABORT`, `TX_C_TABORT_SPECIAL`, and `TX_C_TABORT_NO_SPECIAL` from the same family’s `extended.json`.
- Risks and study notes: Unlike z17’s transaction metrics, there is no `has_event` guard, so this expression assumes the referenced events exist on any target using this file. The metric is a raw transaction-attempt volume, not a success rate.
