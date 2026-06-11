# Research: sources/bpf-next/tools/lib/perf/include/perf/schedstat-v15.h

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/include/perf/schedstat-v15.h`
Macro-driven field list for schedstat v15 CPU/domain payloads, intended to be included multiple times under different macro definitions to generate structs or derived views. Its integration role is ABI schema definition rather than executable logic; risk is entirely version/layout drift and consumers needing to keep macro contracts (`CPU_FIELD`, `DOMAIN_FIELD`, optional derived/category macros) consistent.
