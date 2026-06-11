# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/uncore-hha.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/uncore-hha.json`
Defines Hip08 HHA/home-agent uncore events, including received operation counts by source, DDR transfer sizes, spill/back-invalidate counts, snoop traffic, response traffic, and directory lookup/hit/home-migrate counters. It depends on `Unit: hisi_sccl,hha` and raw `ConfigCode`s, making it specific to uncore coherence/fabric analysis. Risk is domain specificity: names like `sdir`/`edir` and migration counters need platform knowledge to interpret correctly.
