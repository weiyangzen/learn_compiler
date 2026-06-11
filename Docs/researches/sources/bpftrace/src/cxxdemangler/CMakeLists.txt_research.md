# Research: sources/bpftrace/src/cxxdemangler/CMakeLists.txt

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/cxxdemangler/CMakeLists.txt`
- Purpose: builds two alternative C++ demangler backends.
- Important symbols/configuration: `cxxdemangler_stdlib` and `cxxdemangler_llvm` static libraries.
- Dependencies/integration: selection likely happens in higher-level build logic, not shown here.
- Risks: dual-backend setup can create inconsistent demangling behavior across builds.
- Study notes: source split isolates ABI/libstdc++ dependency from LLVM dependency.
