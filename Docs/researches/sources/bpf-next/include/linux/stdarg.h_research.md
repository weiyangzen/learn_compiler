# Research: sources/bpf-next/include/linux/stdarg.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/stdarg.h`
- Purpose / key symbols / deps: kernel `va_list` wrapper over compiler builtins, defining `va_start`, `va_end`, `va_arg`, and `va_copy`.
- Integration / risks / study notes: purely compiler-facing portability glue. Behavior is whatever the compiler builtin ABI provides.
