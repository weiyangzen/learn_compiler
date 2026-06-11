# Research: sources/bpf-next/tools/lib/perf/include/perf/schedstat-v17.h

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/include/perf/schedstat-v17.h`
Version 17 schema expands imbalance tracking into load/util/task/misfit components for busy/idle/newidle cases, increasing semantic detail versus v15/v16. Integration is again via macro expansion into record structs; risk is that tooling assuming old single `*_imbalance` fields will misread newer records unless it gates on `version`.
