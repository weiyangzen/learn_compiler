# Research: sources/bpf-next/tools/perf/tests/kallsyms-split.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/kallsyms-split.c`
- Purpose: reproduces a kernel/module symbol collision case to ensure a bad module symbol does not incorrectly split the kernel kallsyms map.
- Key symbols: synthetic `/proc/version`, `/proc/modules`, and `/proc/kallsyms` contents define `bad_symbol` both in kernel and module space; `test__kallsyms_split()` creates a fake proc root, loads kernel maps, then asserts `main_symbol3` resolves inside `machine__kernel_map(&m)`.
- Dependencies/integration: exercises `machine__create_kernel_maps`, `map__load`, `machine__find_kernel_symbol_by_name`, and symbol-loading configuration flags `ignore_vmlinux`, `ignore_vmlinux_buildid`, and `allow_aliases`.
- Risks/study notes: signal handlers are installed for temp-dir cleanup but never restored; the test is highly parser-sensitive because it depends on exact `/proc` text layout.
