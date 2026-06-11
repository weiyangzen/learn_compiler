# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/extended.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/extended.json`
- Purpose and symbols: Extended z17 `CPU-M-CF` event catalog spanning TLB activity, cache-source attribution, transactional execution, branch prediction, decimal/vector execution, deflate, NNPA, and SMT diagnostics. Important symbols include `DTLB2_*`, `ITLB2_*`, `L1C_TLB2_MISSES`, `TX_*`, `DFLT*`, `NNPA_*`, and `MT_DIAG_CYCLES_*`.
- Dependencies and integration: `transaction.json` directly depends on several names here, especially `TX_*`, `DTLB2_*`, `ITLB2_*`, `L1C_TLB2_MISSES`, and the cache-source counters (`DCW_*`, `ICW_*`, `IDCW_*`). The file also extends perf’s event namespace for z17-specific analysis beyond generic cycle/instruction counts.
- Risks and study notes: The file mixes several hardware domains in one namespace, so typo-level drift in event names would break metric expressions silently. Cache-source events are fine-grained and semantically dense; study them as a hierarchy of source locations and intervention modes. Some NNPA/PLO-related names (`NNPA_COMPL_LOCK`, `NNPA_RETRY_LOCK`) describe lock operations rather than neural ops, so the prefix is not a reliable semantic classifier.
