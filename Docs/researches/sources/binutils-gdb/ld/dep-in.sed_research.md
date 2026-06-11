# Research: sources/binutils-gdb/ld/dep-in.sed

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/dep-in.sed`
Purpose: Sed postprocessor for dependency files, normalizing multiline make dependencies and rewriting source/include paths into make variables. Important transforms: joins backslash-newline continuations, strips `./`, substitutes `@INCDIR@`, `@BFDDIR@`, `@SRCDIR@`, drops host-specific BFD headers and `../intl/libintl.h`, then rewrites spaces into make-style continuation lines. Dependencies/integration: used by build rules generating dependency includes for ld sources. Risks/study: path-based filters are brittle if directory layout changes; the trailing `A`/`B` marker trick is non-obvious and worth reading with the generated make fragment in mind.
