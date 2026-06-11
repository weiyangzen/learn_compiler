# Research: sources/bpf-next/tools/perf/trace/beauty/arch_errno_names.sh

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/arch_errno_names.sh`
Purpose: code generator that preprocesses per-arch `errno.h` headers and emits C lookup functions plus an arch-selector function. Important functions are `arch_string`, `asm_errno_file`, `create_errno_lookup_func`, `process_arch`, and `create_arch_errno_table_func`; dependencies are `gcc -E -dM`, `grep`, `awk`, `sort`, and the tools include tree. Risk/study notes: parsing relies on macro shape and shell pipelines, arch matching normalizes names to lowercase/underscore form, and the fallback path is `asm-generic/errno.h`.
