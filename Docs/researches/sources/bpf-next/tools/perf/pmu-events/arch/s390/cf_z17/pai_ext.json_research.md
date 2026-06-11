# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/pai_ext.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/pai_ext.json`
- Purpose and symbols: `PAI-EXT` event table for z17 neural-network processing assist counters, starting with aggregate `NNPA_ALL` and then per-operation counters such as `NNPA_ADD`, `NNPA_CONVOLUTION`, `NNPA_MATMUL_OP`, `NNPA_GELU`, `NNPA_REDUCE`.
- Dependencies and integration: This complements the `CPU-M-CF` NNPA lock/usage counters in `extended.json` by exposing function-level PAI counters on a separate unit. Perf must preserve these exact `EventName` values for users correlating AI accelerator usage with core-side events.
- Risks and study notes: Several counters are opaque condition buckets (`NNPA_SMALLBATCH`, `NNPA_LARGEDIM`, `NNPA_1MFRAME`, etc.) whose meaning is deferred to “Principles of Operation”; visible JSON alone does not define the triggering predicates. One reserved entry (`NNPA_IBM_RESERVED_9`) signals that the numeric space is not fully stable from a semantic point of view.
