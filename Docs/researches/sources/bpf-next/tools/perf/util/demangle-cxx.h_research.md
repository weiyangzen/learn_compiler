# Research: sources/bpf-next/tools/perf/util/demangle-cxx.h

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/demangle-cxx.h`
- Purpose: C/C++ compatible declaration for the C++ demangler wrapper.
- Important symbols/config:
  - `extern "C"` guard and `char *cxx_demangle_sym(const char *str, bool params, bool modifiers);`
- Dependencies: `stdbool.h`.
- Integration role: small interop header between C perf code and the C++ implementation unit.
- Risks:
  - Ownership of the returned string is implicit, not documented in the header itself.
- Study notes:
  - Include guard name differs slightly from file path but is consistent within the file.
