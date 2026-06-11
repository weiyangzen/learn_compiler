# Research: sources/bpftrace/src/btf/CMakeLists.txt

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/btf/CMakeLists.txt`
- Purpose: builds the lower-level `btf` static library from `btf.cpp`, `compat.cpp`, `helpers.cpp`, and `irbuilder.cpp`.
- Important symbols/configuration: `add_library(btf STATIC ...)`, dependency on `util`.
- Dependencies/integration: packages the standalone BTF type-system helpers separately from the higher-level runtime `BTF` class in `src/btf.cpp`.
- Risks: no explicit libbpf/LLVM linkage shown here, so those likely arrive transitively from parent targets.
- Study notes: this library is the internal BTF manipulation layer, not the runtime kernel-BTF loader.
