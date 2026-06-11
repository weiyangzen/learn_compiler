# Research: sources/binutils-gdb/gdb/m2-lang.c

Source group: `group-000326-bf1b8710a73c`
Grouped report: `Docs/researches/groups/group-000326-bf1b8710a73c_research.md`

## `sources/binutils-gdb/gdb/m2-lang.c`

- Purpose: runtime Modula-2 language support: expression helpers, language registration details, character/string printing behavior, and per-architecture builtin type initialization.
- Important symbols:
  - `eval_op_m2_high`: handles `HIGH`, including Modula-2 unbounded arrays represented as structs with `_m2_high`.
  - `eval_op_m2_subscript`: supports normal arrays and synthetic unbounded-array layout via `_m2_contents`.
  - `m2_language::language_arch_info`: registers primitive types and bool/string traits.
  - `m2_wchar_printer`: custom printer that preserves historical `\e` escape handling.
  - `build_m2_types` / `builtin_m2_type`: lazily allocate builtin Modula-2 types per `gdbarch`.
- Dependencies: expression/value/type/language infrastructure, `m2-exp.h`, `m2-lang.h`, character printing, and helpers from other M2 files such as `m2_is_unbounded_array`.
- Integration role: supplies the executable semantics for the AST nodes in `m2-exp.h` and populates the `m2_language` singleton’s architecture-specific type table.
- Risks:
  - Unbounded-array handling depends on exact field names `_m2_contents` and `_m2_high`.
  - `EVAL_AVOID_SIDE_EFFECTS` path for `HIGH` returns the operand directly, which is conservative but not a fully computed value.
- Study notes: this is the semantic core of Modula-2 support; pretty-printing lives elsewhere (`m2-typeprint.c`, `m2-valprint.c`).
