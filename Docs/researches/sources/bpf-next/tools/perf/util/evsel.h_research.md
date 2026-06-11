# Research: sources/bpf-next/tools/perf/util/evsel.h

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/evsel.h`
- Purpose: public/local declaration surface for perf’s extended event selector abstraction.
- Important symbols/config:
  - `struct evsel` extends `struct perf_evsel` with naming, grouping, counts, BPF integration, tool-event state, sample synthesis flags, PMU pointer, and fallback/open metadata.
  - `struct perf_missing_features` centralizes probed kernel capability gaps.
  - Inline helpers cover CPU access, group membership, dummy/BPF/clock/offcpu/hybrid checks, branch/callchain presence, and leader traversal.
  - Iteration macros: `for_each_group_member*`, `for_each_group_evsel*`.
- Dependencies: `internal/evsel.h`, `perf/evsel.h`, PMU headers, `symbol_conf`, perf ABI headers.
- Integration role: the struct layout is the contract shared across perf util modules; many behaviors in `evsel.c`, stat/report code, and PMU backends depend on these fields existing and being copied/freed correctly.
- Risks:
  - The anonymous grouped field block makes lifetime management easy to miss; `evsel__clone()`/`evsel__exit()` must stay aligned with struct changes.
  - Multiple booleans encode open/runtime state; misuse can cause hard-to-debug behavior changes.
- Study notes:
  - Use this header as the field map while reading `evsel.c`.
  - Pay attention to which fields are parse-time inputs versus runtime/open-time outputs.
