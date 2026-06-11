# Research: sources/bpf-next/tools/sched_ext/scx_cpu0.bpf.c

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/scx_cpu0.bpf.c`
Minimal demo scheduler that funnels all runnable work toward CPU0, either directly into a custom DSQ (`DSQ_CPU0`) or locally if affinity prevents CPU0 execution. Important pieces are a percpu stats map with `[local, cpu0]` counters, simple `select_cpu` returning 0, and a `dispatch` path that only drains the custom DSQ on CPU0. It integrates with sched_ext DSQ creation and exit reporting but avoids complex compat logic. Risk: by design it can create severe imbalance and is mainly useful for stress-testing bypass/load-balancing behavior.
