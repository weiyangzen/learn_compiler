# Research: sources/bpf-next/tools/perf/util/perf-hooks.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf-hooks.h`
- Purpose: public hook API and generated per-hook inline invokers.
- Important symbols: `perf_hook_func_t`, `struct perf_hook_desc`, `perf_hooks__invoke`, `perf_hooks__recover`, `perf_hooks__set_hook`, `perf_hooks__get_hook`, and generated `perf_hooks__invoke_<name>()`.
- Dependencies/integration: consumes `perf-hooks-list.h` via X-macro expansion.
- Risks/study notes: hook names are string-keyed at runtime; headers expose generated global descriptors, so hook set is compile-time fixed.
