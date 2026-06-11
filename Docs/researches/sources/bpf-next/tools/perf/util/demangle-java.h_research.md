# Research: sources/bpf-next/tools/perf/util/demangle-java.h

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/demangle-java.h`
- Purpose: declaration and flag definition for Java demangling.
- Important symbols/config:
  - `JAVA_DEMANGLE_NORET` suppresses return-type demangling.
  - Declares `java_demangle_sym(const char *str, int flags)`.
- Dependencies: none beyond the preprocessor.
- Integration role: tiny public interface for Java-specific demangling.
- Risks:
  - Flag space is minimal and undocumented beyond the single macro.
- Study notes:
  - Return is heap-allocated or `NULL`, matching the C++/OCaml demangler style.
