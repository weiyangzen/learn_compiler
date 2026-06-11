# Research: sources/bpftrace/src/util/strings.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/strings.h`
Declares string utilities and inline trim helpers. This is a common low-level dependency across parsing, symbol handling, and process code. Study note: trims mutate in place and are not locale-aware.
