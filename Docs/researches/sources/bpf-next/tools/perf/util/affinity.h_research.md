# Research: sources/bpf-next/tools/perf/util/affinity.h

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/util/affinity.h`
Purpose: affinity helper interface.

Important symbols/configuration: `struct affinity` plus setup/set/cleanup helpers and `cpu_map__set_affinity`.

Dependencies/integration: shared by code that wants temporary CPU pinning.

Risks: callers must respect setup/cleanup pairing.

Study notes: straightforward header.
