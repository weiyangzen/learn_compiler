# Research: sources/bpf-next/tools/perf/util/topdown.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/topdown.h`
Minimal declaration of the topdown sample-read hook. Integration role is a tiny abstraction boundary for architecture-specific metric support. Study note: absence of more API here is intentional; the hook is capability-like, not a framework.
