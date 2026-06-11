# Research: sources/bpf-next/tools/perf/tests/shell/kwork.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/kwork.sh`
- Purpose: root-only smoke suite for `perf kwork`.
- Important symbols/config: records a short workload, then checks that `report`, `latency`, `timehist`, and `top` emit expected headers.
- Dependencies/integration: requires kernel workqueue tracing support and sufficient privilege.
- Risks/study notes: broad command coverage, shallow semantic checking.
