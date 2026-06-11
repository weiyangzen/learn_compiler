# Research: sources/bpf-next/tools/perf/arch/x86/util/machine.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/machine.c`
- Purpose: x86_64-only helper that creates extra kernel maps for entry trampolines discovered from kallsyms.
- Important symbols/configuration: `extra_kernel_map_info`, `find_extra_kernel_maps()`, and `machine__create_extra_kernel_maps()`; it first finds `_entry_trampoline`, then remaps each `is_entry_trampoline(name)` page with `pgoff` set to that symbol.
- Dependencies/integration/risks: depends on kallsyms parsing, symbol helpers like `is_entry_trampoline()`, and `machine__create_extra_kernel_map()`; if `/proc/kallsyms` access is restricted it exits quietly, so missing maps may be environmental rather than logic bugs.
