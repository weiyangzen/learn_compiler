# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z196/crypto.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z196/crypto.json`
- Purpose and symbols: z196 crypto `CPU-M-CF` table for `PRNG`, `SHA`, `DEA`, and `AES`, each with function, cycle, blocked-function, and blocked-cycle counters.
- Dependencies and integration: It shares the same structural pattern as later s390 crypto files, letting perf present comparable crypto accelerator activity on older hardware, but without z17’s ECC additions.
- Risks and study notes: Cross-generation comparison must account for missing newer symbols; metric authors cannot assume `ECC_*` or other z17-era extensions exist here. “Blocked” counters again measure contention and access latency, not successful operation count.
