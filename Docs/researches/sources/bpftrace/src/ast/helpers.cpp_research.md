# Research: sources/bpftrace/src/ast/helpers.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/helpers.cpp`
Purpose: small semantic classification helpers for functions/languages/type-name prefixes. Important symbols: `UNSAFE_BUILTIN_FUNCS` (`system`), `COMPILE_TIME_FUNCS` (`cgroupid`), supported uprobe language set (`cpp`), and `is_type_name()` via `STRUCT_PREFIX`/`UNION_PREFIX`/`ENUM_PREFIX`. Dependencies/integration: used by passes/type logic to gate unsafe builtins, compile-time-only calls, and language-specific features. Risks/study notes: all policy is hardcoded sets; expansion requires source changes rather than registry/config.
