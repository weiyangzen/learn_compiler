# Research: sources/bpf-next/tools/perf/util/intlist.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/intlist.h`
Header for the RB-tree-backed integer list. It exposes node/container structs, CRUD APIs, count/empty helpers, and iteration macros over cached RB-tree order. Important detail: `priv` makes each integer entry extensible without another lookup structure. Risk is mainly caller-side lifetime management of `priv`, since this utility only frees the node itself.
