# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/memory.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/memory.json`
A minimal Monaka file exposing `MEM_ACCESS` and `MEM_ACCESS_RD` as architected aliases. It depends on ARM generic memory-access semantics and likely serves generic `perf stat` reporting. Study note: write-side traffic is implied by `MEM_ACCESS` but not separately surfaced here.
