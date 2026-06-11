# Research: sources/binutils-gdb/binutils/dep-in.sed

Source group: `group-000156-b6b63285201c`
Grouped report: `Docs/researches/groups/group-000156-b6b63285201c_research.md`

## `sources/binutils-gdb/binutils/dep-in.sed`

- Purpose: sed script that rewrites dependency output into a normalized makefile fragment format.
- Important transformations:
  - Joins backslash-continued lines into one logical line.
  - Rewrites directory placeholders:
    - `@INCDIR@` -> `$(INCDIR)`
    - `@BFDDIR@` -> `$(BFDDIR)`
    - `@TOPDIR@/include` -> `$(INCDIR)`
    - `@TOPDIR@/bfd` -> `$(BFDDIR)`
    - strips `@SRCDIR@/` and `@OBJDIR@/`
  - Drops ` ../intl/libintl.h` dependencies.
  - Normalizes whitespace, prefixes first token with `A`, then converts spaces into ` \` newline `B` sequences, and appends a trailing continuation.
- Integration role:
  - Part of build dependency generation plumbing; likely post-processes compiler-emitted depfiles into a project-specific include format.
- Risks:
  - The script is heavily format-dependent; changes in upstream depfile syntax or placeholder conventions could break it.
  - The `A`/`B` marker strategy is opaque without the surrounding make logic.
- Study notes:
  - Best read together with the make rules that invoke it; on its own, it clearly normalizes dependency paths but not the final consumer semantics.
