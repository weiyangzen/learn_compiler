# Research: sources/bpf-next/tools/sched_ext/include/scx/enums.bpf.h

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/include/scx/enums.bpf.h`
Thin wrapper header that currently just includes `enums.autogen.bpf.h`. Its role is API stability so callers include a stable path while generated content changes underneath. No runtime logic beyond macro exposure. Low risk except generated-file staleness.
