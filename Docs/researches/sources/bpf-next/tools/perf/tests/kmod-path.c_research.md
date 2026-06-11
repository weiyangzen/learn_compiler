# Research: sources/bpf-next/tools/perf/tests/kmod-path.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/kmod-path.c`
- Purpose: validates kernel-module path parsing and kernel-module classification heuristics.
- Key symbols: `test()` wraps `__kmod_path__parse` and checks `kmod`, compression flag `comp`, and derived display name; `test_is_kernel_module()` validates `is_kernel_module(path, cpumode)` under several cpumodes.
- Dependencies/integration: exercises DSO/event-path parsing rules for plain `.ko`, compressed `.ko.gz` when zlib is enabled, bracketed pseudo-paths like `[test_module]`, and exclusions such as `[vdso]` and `[kernel.kallsyms]`.
- Risks/study notes: behavior is build-flag dependent (`HAVE_ZLIB_SUPPORT`); the test codifies name normalization from `x-x.ko` to `"[x_x]"`, which matters for symbol/UI consistency.
