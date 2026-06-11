# Research: sources/bpf-next/tools/lib/bpf/libbpf_common.h

Source group: `group-004427-1fb88b2982ce`
Grouped report: `Docs/researches/groups/group-004427-1fb88b2982ce_research.md`

## `sources/bpf-next/tools/lib/bpf/libbpf_common.h`
- Purpose: shared user-facing helper macros for symbol visibility, deprecation, version gating, overload emulation, and options-struct initialization/reset.
- Important symbols/configuration: `LIBBPF_API`, `LIBBPF_DEPRECATED`, `LIBBPF_DEPRECATED_SINCE`, `__LIBBPF_CURRENT_VERSION_GEQ`, overload helpers like `___libbpf_overload`, and `LIBBPF_OPTS` / `LIBBPF_OPTS_RESET`.
- Dependencies: includes `libbpf_version.h` for compile-time version gating and `<string.h>` for `memset`/`memcpy`.
- Integration role: standardizes how public options structs are safely initialized and how deprecations are activated relative to the current libbpf version.
- Risks: macro-heavy; depends on callers following the `.sz` convention. The comments note padding-byte initialization is best-effort, not formally guaranteed by C.
- Study notes: `LIBBPF_OPTS` is central to most call sites in the C files here; it zeroes structs, sets `.sz`, and supports designated initializers without forcing callers to manually maintain future-compatible sizing.
