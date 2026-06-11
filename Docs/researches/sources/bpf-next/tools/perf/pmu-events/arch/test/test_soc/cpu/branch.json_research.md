# Research: sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/cpu/branch.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/cpu/branch.json`
- Purpose and symbols: Test SoC CPU branch event table with two local events, `bp_l1_btb_correct` and `bp_l2_btb_correct`.
- Dependencies and integration: It contributes branch-domain events to the synthetic `test_soc/cpu` dataset, likely for parser and discovery tests rather than real hardware profiling coverage.
- Risks and study notes: Naming is lowercase and SoC-specific, unlike many production PMU files; that is useful for validating case and naming flexibility in the loader.
