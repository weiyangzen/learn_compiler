# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/pipeline.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/pipeline.json`
Goldmont Plus pipeline catalog largely mirrors Goldmont but adds `INST_RETIRED.PREC_DIST` and `MACHINE_CLEARS.PAGE_FAULT`, and keeps the main branch/uop/issue/load-block families. It is the central event file for top-level core analysis on this microarchitecture; notable visible risks are inconsistent-looking metadata such as `PEBS: "2"` on fixed `INST_RETIRED.ANY` despite text saying PEBS records are unavailable, plus several `MACHINE_CLEARS.*` sample values that differ from nearby families.
