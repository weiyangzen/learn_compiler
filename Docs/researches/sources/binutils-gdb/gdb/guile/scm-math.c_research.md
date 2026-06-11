# Research: sources/binutils-gdb/gdb/guile/scm-math.c

Source group: `group-000314-97efac4c7947`
Grouped report: `Docs/researches/groups/group-000314-97efac4c7947_research.md`

## `sources/binutils-gdb/gdb/guile/scm-math.c`
- Purpose: provides arithmetic, bitwise, comparison, and Scheme-to-`<gdb:value>` conversion helpers so Guile code can operate in target type semantics rather than host semantics.
- Important symbols: unary/binary opcode enums, `vlscm_unop[_gdbthrow]`, `vlscm_binop[_gdbthrow]`, rich comparisons `value=?`/`value<?`/etc., and conversion core `vlscm_convert_typed_value_from_scheme`.
- Dependencies/integration: built on GDB `value_*` operations, current architecture/language, builtin target types, string conversion via target charset, and lazy-string conversion from `scm-lazy-string.c`.
- Risks/study notes: pointer arithmetic gets special handling for add/sub, including pointer difference returning builtin target `long`; numeric conversion is target-width aware but still bounded by what Guile integer predicates can represent on the host side; this file is the main coercion boundary for many higher-level APIs, so conversion errors here propagate widely.
