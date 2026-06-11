# Research: sources/bpftrace/src/btf/compat.h

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/btf/compat.h`
- Purpose: declares the compatibility layer from `bpftrace::btf` types to `SizedType`.
- Important symbols/configuration: `CompatTypeError`, `CompatTypeCache`, `compatTypeFor<>`, overload declarations for each supported BTF wrapper.
- Dependencies/integration: purely an adapter header used where legacy code needs types extracted from the standalone BTF library.
- Risks: template dispatch falls back to overload availability; unsupported types surface runtime errors rather than compile-time exclusion.
- Study notes: the zero-arg `getCompatType(type)` helper always starts with a fresh cache, so recursive reuse only happens within one conversion tree.
