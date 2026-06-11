# Research: sources/binutils-gdb/gdb/m2-valprint.c

Source group: `group-000326-bf1b8710a73c`
Grouped report: `Docs/researches/groups/group-000326-bf1b8710a73c_research.md`

## `sources/binutils-gdb/gdb/m2-valprint.c`

- Purpose: Modula-2 value pretty-printer, including sets, long sets, strings, pointers, unbounded arrays, and record/union display.
- Important symbols:
  - `get_long_set_bounds` shared helper for long-set range discovery.
  - `m2_print_long_set` renders packed long-set struct representations as `{a, b..c}`.
  - `m2_print_unbounded_array` dereferences `_m2_contents` and `_m2_high` to print array contents plus `HIGH`.
  - `print_unpacked_pointer` and `print_variable_at_address` customize pointer display.
  - `m2_language::value_print_inner` is the main dispatcher for runtime values.
- Dependencies: generic value printing, type printing, language support, target memory access, `m2-lang.h`, and C++/generic field printers.
- Integration role: supplies the Modula-2-specific runtime display layer complementary to `m2-typeprint.c`. It recognizes the same structural encodings for long sets and unbounded arrays.
- Risks:
  - Pointer printing mixes raw address display, function-pointer symbolization, and string dereference heuristics; behavior depends on type/format flags.
  - Unbounded-array printing trusts `_m2_high` and pointer contents from inferior memory.
  - Long-set printing iterates bit-by-bit across computed bounds; malformed type metadata can trigger errors.
- Study notes: `m2-typeprint.c` explains what a type looks like; this file shows how values stored with those encodings are reconstructed for display.
