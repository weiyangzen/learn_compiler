# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_zec12/crypto.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_zec12/crypto.json`
- Purpose and symbols: zEC12 crypto event table for `PRNG`, `SHA`, `DEA`, and `AES`, using the same 64-79 code range and naming pattern as z196.
- Dependencies and integration: Perf can reuse the symbolic model for crypto accelerator accounting on zEC12, again limited to classic algorithms and contention counters.
- Risks and study notes: The file is easy to compare against z196 and can be treated as a compatibility baseline for pre-z17 crypto PMU support. Absence of ECC/PAI-style detail is itself an architectural constraint visible in the JSON.
