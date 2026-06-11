# Research: sources/bpf-next/tools/perf/util/perf-hooks-list.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf-hooks-list.h`
- Purpose: X-macro list of supported hook names.
- Important symbols: `record_start`, `record_end`, `test`.
- Dependencies/integration: included multiple times by `perf-hooks.c` and `perf-hooks.h` to generate descriptors and inline invokers.
- Risks/study notes: adding/removing hooks here changes both ABI-like symbol exposure and runtime hook registry contents.
