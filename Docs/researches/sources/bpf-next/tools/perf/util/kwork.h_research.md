# Research: sources/bpf-next/tools/perf/util/kwork.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/kwork.h`
Large header defining the in-memory model for `perf kwork` tracing/reporting. It describes a hierarchy of work classes, work items, and timestamped “atoms,” plus reporting modes (`runtime`, `latency`, `timehist`, `top`), trace types (`raise/entry/exit`), top-report CPU runtime accounting, and a `perf_kwork` controller that embeds filter options, statistics, and BPF/non-BPF hooks. Dependencies are perf tool/time APIs, Linux bitmap/list/rbtree types, and optional `HAVE_BPF_SKEL` support. Integration role is architectural: implementation files can share these data structures and select BPF or fallback stubs through the conditional inline API. Risks: complex ownership/lifetime across list/RB-tree structures and atom pages, plus heavy compile-time feature branching.
