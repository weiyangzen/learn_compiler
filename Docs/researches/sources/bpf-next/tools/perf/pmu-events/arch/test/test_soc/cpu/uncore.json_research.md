# Research: sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/cpu/uncore.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/cpu/uncore.json`
- Purpose and symbols: Synthetic uncore PMU event set mixing several unit namespaces: `hisi_sccl,ddrc`, `CBO`, `hisi_sccl,l3c`, `imc_free_running`, and `imc`.
- Dependencies and integration: It tests perf handling of uncore units, vendor-prefixed names (`uncore_hisi_*`, `uncore_imc_*`), counter-control fields (`CounterMask`, `Invert`, `EdgeDetect`), and event names containing hyphens.
- Risks and study notes: The file intentionally mixes naming conventions and unit syntaxes, so consumers cannot assume a normalized unit format. `event-hyphen` and `event-two-hyph` are likely parser edge cases for event-name tokenization.
