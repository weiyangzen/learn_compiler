# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/uncore-l3c.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/uncore-l3c.json`
Defines Hip08 uncore L3 cache controller events for `cpipe`/`spipe` read/write/hit traffic, victim operations, retries, and dropped prefetches under `Unit: hisi_sccl,l3c`. This is slice/controller-level visibility rather than core-level cache behavior. Risk is that counts are local to the uncore unit and not normalized to bytes or latency.
