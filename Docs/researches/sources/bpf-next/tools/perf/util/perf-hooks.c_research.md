# Research: sources/bpf-next/tools/perf/util/perf-hooks.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf-hooks.c`
- Purpose: runtime hook registry and safe-ish invocation wrapper for optional perf hooks.
- Important symbols: `perf_hooks__invoke`, `perf_hooks__recover`, `perf_hooks__set_hook`, `perf_hooks__get_hook`, generated `__perf_hook_desc_*` and `__perf_hook_func_*`.
- Dependencies/integration: uses `sigsetjmp/siglongjmp` to recover from hook-triggered faults and nulls out a crashing hook function after a SIGSEGV recovery path calls `perf_hooks__recover`.
- Risks/study notes: recovery relies on external signal-handler cooperation and a single global `current_perf_hook`; hook invocation is process-global and not thread-isolated.
