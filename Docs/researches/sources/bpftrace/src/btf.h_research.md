# Research: sources/bpftrace/src/btf.h

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/btf.h`
- Purpose: declares the public BTF service used by the rest of bpftrace for type lookup, argument resolution, module loading, and BTF-derived metadata queries.
- Important symbols/configuration: `RT_BTF_PREFIXES`, `BTF_ANON_STRUCT_PREFIX`, `FuncParamLists`, `BTF::BTFObj`, `BTF::BTFId`, `enum_defs_`, state machine (`INIT`, `ERROR`, `VMLINUX_LOADED`, `VMLINUX_AND_MODULES_LOADED`).
- Dependencies/integration: exposes only the higher-level API, while hiding libbpf iteration/search details. `CreateParseBTFPass()` makes BTF loading part of the AST pass manager.
- Risks: `has_data()` performs lazy loading as a side effect; public APIs can yield partial capability depending on whether only vmlinux or also modules are loaded.
- Study notes: this header defines two parallel type systems in the repo: this high-level `BTF` that maps into legacy `SizedType`, and the separate `bpftrace::btf::Types` library under `src/btf/`.
