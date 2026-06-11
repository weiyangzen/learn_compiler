# Research: sources/bpf-next/tools/perf/builtin-kallsyms.c

Source group: `group-004441-a214a0daa8d2`
Grouped report: `Docs/researches/groups/group-004441-a214a0daa8d2_research.md`

## `sources/bpf-next/tools/perf/builtin-kallsyms.c`
- Purpose: implements `perf kallsyms`, a small lookup utility for kernel and module symbols in the running system.
- Important symbols/config:
  - `__cmd_kallsyms()` builds a `perf_env`, seeds it with the current command line, constructs a kallsyms-backed `machine`, and resolves each requested symbol name with `machine__find_kernel_symbol_by_name()`.
  - Output shows DSO short/long names and mapped/unmapped symbol ranges.
- Dependencies/integration:
  - Uses perf environment and machine abstractions rather than reading `/proc/kallsyms` directly in this file.
  - Requires symbol initialization in `cmd_kallsyms()`; also sets `symbol_conf.try_vmlinux_path` when no explicit vmlinux was provided.
- Risks:
  - Only reports exact-name matches exposed through `machine__find_kernel_symbol_by_name()`.
  - Behavior depends on kallsyms readability and symbol-loading state for kernel/modules.
- Study notes:
  - This is a good minimal example of perf’s `machine`/`map`/`symbol` lookup stack without event processing noise.
