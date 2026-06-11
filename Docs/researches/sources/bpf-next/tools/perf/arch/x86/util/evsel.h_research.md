# Research: sources/bpf-next/tools/perf/arch/x86/util/evsel.h

Source group: `group-004438-debde4d4535b`
Grouped report: `Docs/researches/groups/group-004438-debde4d4535b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/evsel.h`
- Purpose: minimal x86-local declaration surface for `evsel__sys_has_perf_metrics()`.
- Important symbols: single prototype, guarded by `_EVSEL_H`.
- Dependencies: relies on the full `struct evsel` definition being visible at include sites through other headers.
- Integration role: exposes the x86 perf-metrics capability check to sibling x86 utility code without pulling in the implementation file.
- Risks: very thin header; any signature drift in `evsel.c` would require manual synchronization.
- Study notes: this header is intentionally narrow and only exists to break include dependencies cleanly.
