# Research: sources/bpf-next/tools/include/nolibc/compiler.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/compiler.h`
Purpose: compiler feature/attribute abstraction layer for nolibc.

Important symbols/configuration: `__nolibc_has_attribute/feature`, alignment macros, `__nolibc_entrypoint`, `__no_stack_protector`, `__nolibc_fallthrough`, version helpers, `__nolibc_static_assert`, `_NOLIBC_OPTIMIZER_HIDE_VAR`, `__nolibc_no_sanitize_undefined`.

Dependencies/integration: foundational for arch entrypoints, stack protector code, and formatting/runtime tricks.

Risks/study notes: many later headers assume these attributes exist or degrade cleanly. `__nolibc_entrypoint` switches between naked and optimized-function fallback depending on compiler capability.
