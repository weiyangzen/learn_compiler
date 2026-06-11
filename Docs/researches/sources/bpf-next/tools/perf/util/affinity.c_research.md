# Research: sources/bpf-next/tools/perf/util/affinity.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/util/affinity.c`
Purpose: optional CPU-affinity management to reduce perf-event-open IPI overhead.

Important symbols/configuration: `affinity__setup`, `affinity__set`, `affinity__cleanup`, `cpu_map__set_affinity`, and helper `get_cpu_set_size()`. `struct affinity` tracks original and temporary CPU masks.

Dependencies/integration: uses `sched_getaffinity/setaffinity`, bitmap helpers, `cpu__max_cpu()`, and `perf_cpu_map`.

Risks: affinity changes are treated as best-effort and errors are ignored in some paths; mask sizing is heuristic (`min 4096 bits`); callers must cleanup to restore original affinity.

Study notes: not UI-specific despite location in `util/`; it is runtime optimization glue for event setup.
