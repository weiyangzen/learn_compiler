# Research: sources/bpf-next/tools/perf/util/demangle-cxx.cpp

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/demangle-cxx.cpp`
- Purpose: C++ symbol demangling shim that picks one available backend at build time.
- Important symbols/config:
  - Single exported function `cxx_demangle_sym(const char *str, bool params, bool modifiers)`.
  - Backend priority is `bfd_demangle` first, then `cplus_demangle`, then `abi::__cxa_demangle`, else `NULL`.
  - `DMGL_PARAMS` / `DMGL_ANSI` flags control argument/modifier inclusion for libbfd/libiberty-style demanglers.
- Dependencies:
  - Optional libbfd, libiberty/cplus-demangle, or C++ ABI demangler support.
- Integration role: isolates toolchain/library variation behind one C-callable function.
- Risks:
  - Returned strings are heap-allocated by backend conventions; callers must free them consistently.
  - `__cxa_demangle` path ignores the `params/modifiers` flags because that API has no equivalent controls.
- Study notes:
  - The file is C++ only to use `abi::__cxa_demangle`, but exports a C ABI symbol for the rest of perf.
