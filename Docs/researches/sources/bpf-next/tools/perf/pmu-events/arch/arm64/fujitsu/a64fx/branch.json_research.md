# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/branch.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/branch.json`
This file is the minimal A64FX branch-event exposure. It only advertises `BR_MIS_PRED` and `BR_PRED`, relying on common arm64 encodings for actual meaning. Its integration role is to opt A64FX into standard speculative branch observability; the main study note is that branch analysis in this subset is intentionally sparse unless paired with other A64FX files.
