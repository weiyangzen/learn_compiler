# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/cpus2use.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/cpus2use.sh`
- Purpose: estimates how many host CPUs rcutorture should consume.
- Important symbols: honors `TORTURE_ALLOTED_CPUS`, otherwise counts CPUs from `/proc/cpuinfo`, optionally uses `mpstat` idle percentage, then clamps to at least 1 and at least 10% of total.
- Dependencies/integration: fallback used by `configNR_CPUS.sh` and scheduling logic.
- Risks/study notes: host-side heuristic, not topology-aware; if `mpstat` is absent it assumes all CPUs are usable.
