# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/pai_crypto.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/pai_crypto.json`
- Purpose and symbols: Large z17 `PAI-CRYPTO` event map for Processor Activity Instrumentation crypto functions, with `EventCode` 4096-4268. It enumerates per-instruction/per-algorithm outcomes for `KM`, `KMC`, `KMA`, `KMF`, `KMCTR`, `KMO`, `KIMD`, `KLMD`, `KMAC`, `PCC`, `PRNO`, `KDSA`, and `PCKMO`.
- Dependencies and integration: Perf depends on exact `Unit: "PAI-CRYPTO"` plus the symbolic names to expose accelerator-function counters distinct from `CPU-M-CF` counters. The table is effectively a schema for mapping IBM crypto instruction/function variants to perf event names.
- Risks and study notes: This file is highly ABI-like: a wrong code/name pairing would mislabel hardware counts without obvious runtime failure. There are reserved slots (`IBM_RESERVED_*`) and mixed completion semantics (`CC=0`, `CC=0 or CC=2`, or no CC clause), so study the `PublicDescription` text carefully before comparing counters across instruction families.
