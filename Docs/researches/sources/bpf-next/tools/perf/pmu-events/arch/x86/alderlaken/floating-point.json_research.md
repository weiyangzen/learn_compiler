# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/floating-point.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/floating-point.json`
Small FP-focused raw event set for Alder Lake-N. Key symbols are `ARITH.FPDIV_ACTIVE`, `ARITH.FPDIV_UOPS`, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`, mapping FP divider activity, retired divider uops, and FP-assist clears via `EventCode`/`UMask`. These events support workload characterization and some machine-clear diagnostics in metric formulas. Risks: `MACHINE_CLEARS.FP_ASSIST` counts assists, not FP instruction volume, so it should not be interpreted as FLOP throughput. Study notes: pair `FPDIV_ACTIVE` with retired divider counts to distinguish latency/occupancy from instruction frequency.
