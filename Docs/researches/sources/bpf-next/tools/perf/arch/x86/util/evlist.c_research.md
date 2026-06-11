# Research: sources/bpf-next/tools/perf/arch/x86/util/evlist.c

Source group: `group-004438-debde4d4535b`
Grouped report: `Docs/researches/groups/group-004438-debde4d4535b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/evlist.c`
- Purpose: x86-specific event ordering and automatic event insertion logic, mainly for topdown/perf-metrics handling.
- Important symbols: `arch_evlist__cmp()` customizes event ordering; `arch_evlist__add_required_events()` inserts a slots event when topdown metric events exist without one.
- Ordering policy: topdown slots should sort before metrics, and metrics may be pulled forward unless already grouped with the same leader. There is also a separate rule that `retire_lat` events must not become group leaders, so they sort after non-`retire_lat`.
- Dependencies: architecture helpers from `topdown.h`/`evsel.h`, generic `evlist`/`evsel`, and `topdown_insert_slots_event()`.
- Integration role: supports perf stat regrouping so topdown slots/metrics land in PMU-valid group arrangements even when user event order or grouping is suboptimal.
- Risks: ordering rules are policy-heavy and tied to current topdown constraints, documented with several command-line examples in the comment. Changes in PMU behavior or grouping semantics could make the comparator insufficient or surprising.
- Study notes: the long comment is effectively the design spec. `arch_evlist__cmp()` is not a generic sort; it encodes perf stat regrouping behavior for specific x86 event classes.
