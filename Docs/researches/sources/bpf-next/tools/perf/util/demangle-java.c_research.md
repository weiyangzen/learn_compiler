# Research: sources/bpf-next/tools/perf/util/demangle-java.c

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/demangle-java.c`
- Purpose: parses and demangles OpenJDK-style Java method signatures.
- Important symbols/config:
  - Internal state machine modes: `MODE_PREFIX`, `MODE_CLASS`, `MODE_FUNC`, `MODE_TYPE`, `MODE_CTYPE`.
  - `base_types[]` maps JVM descriptor letters to human-readable primitive names.
  - `__demangle_java_sym()` performs the descriptor walk and renders classes, arrays, args, and return types.
  - `java_demangle_sym()` finds the return-type suffix, allocates an expanded buffer, optionally omits return type via `JAVA_DEMANGLE_NORET`.
- Dependencies: standard C, `symbol.h`, Linux ctype/kernel helpers.
- Integration role: language-specific demangler used when perf sees Java/JIT-style symbols in this descriptor format.
- Risks:
  - Parser is strict; unexpected descriptor shapes return `NULL`.
  - Buffer sizing is heuristic (`3x` input length), though likely adequate for ordinary descriptors.
- Study notes:
  - It targets OpenJDK mangling, not GCJ.
  - Arrays are accumulated with `[` then appended as `[]` after the element type is rendered.
