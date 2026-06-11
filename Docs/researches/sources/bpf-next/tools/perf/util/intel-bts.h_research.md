# Research: sources/bpf-next/tools/perf/util/intel-bts.h

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/intel-bts.h`
- Purpose: public declarations/constants for Intel BTS recording and decoding support.
- Important symbols: `INTEL_BTS_PMU_NAME`, AUXTRACE_INFO private-field indices (`INTEL_BTS_PMU_TYPE` through `INTEL_BTS_SNAPSHOT_MODE`), and `INTEL_BTS_AUXTRACE_PRIV_SIZE`.
- Dependencies: `u64`, perf session/event forward declarations, auxtrace recording layer.
- Integration role: shared contract between BTS producer/consumer sides for the auxtrace private metadata layout.
- Risks: enum order is ABI-like for the auxtrace private array; changes require synchronized producer/consumer updates.
- Study notes: keep this in sync with `intel_bts_process_auxtrace_info()` field extraction.
