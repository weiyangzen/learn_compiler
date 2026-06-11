# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/crypto6.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/crypto6.json`
- Purpose and symbols: z17 `CPU-M-CF` PMU event table for crypto-related counters with `EventCode` 64-83. It adds grouped function/cycle/blocked-function/blocked-cycle counters for `PRNG`, `SHA`, `DEA`, `AES`, and `ECC`, with stable symbolic names such as `ECC_CYCLES_COUNT`.
- Dependencies and integration: This is declarative input for `perf` PMU event loading; downstream metric files or CLI users depend on exact `EventName` strings and numeric `EventCode` values matching z17 hardware.
- Risks and study notes: Naming is mostly regular but ECC uses `_COUNT` suffixes while older families use plain `*_FUNCTIONS`/`*_CYCLES`; that asymmetry matters if metrics are shared across generations. Public descriptions also encode resource-sharing semantics, especially “blocked” counters, which are useful for studying accelerator contention rather than pure crypto throughput.
