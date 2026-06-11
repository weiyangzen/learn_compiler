# Research: sources/bpf-next/tools/perf/util/tool_pmu.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/tool_pmu.h`
Declares the tool-PMU event enum and its helper APIs. The enum itself is important configuration because values are stored in `attr.config`. Study note: consumers must honor `tool_pmu__skip_event()` and the arch-dependent weak hooks, otherwise event exposure will differ across builds.
