# Research: sources/binutils-gdb/gdb/m2-lang.h

Source group: `group-000326-bf1b8710a73c`
Grouped report: `Docs/researches/groups/group-000326-bf1b8710a73c_research.md`

## `sources/binutils-gdb/gdb/m2-lang.h`

- Purpose: public declarations for Modula-2 language support within GDB.
- Important symbols:
  - Type-printing/exported helpers: `m2_print_type`, `m2_is_long_set`, `m2_is_unbounded_array`, `get_long_set_bounds`.
  - `builtin_m2_type` struct describing architecture-specific pervasive types.
  - `m2_language` class, overriding parser, printing, typedef formatting, string detection, array semantics, and default range-checking policy.
- Dependencies: forward declarations for parser/type printing and base `language_defn` API.
- Integration role: ties together parser, value printing, type printing, and language traits so the rest of GDB can treat Modula-2 as a first-class language.
- Risks: several key methods are declared here but defined elsewhere; inconsistent behavior across files would be user-visible in printing/evaluation.
- Study notes: read this header first when navigating the M2 support set; it gives the feature surface before the implementation details.
