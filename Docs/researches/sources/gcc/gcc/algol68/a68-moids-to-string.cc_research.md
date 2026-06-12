# Research: sources/gcc/gcc/algol68/a68-moids-to-string.cc

## Purpose
This file pretty-prints Algol 68 `MOID_T` mode structures into human-readable text for diagnostics, debug dumps, and interface reporting. It handles both simple standard modes and recursively composed modes such as `REF`, `FLEX`, rows, `STRUCT`, `UNION`, and `PROC`.

## Important APIs/data structures
- `a68_moid_to_string(MOID_T *n, size_t w, NODE_T *idf, bool indicant_value)` is the public entry point. It returns a pointer into one of eight rotating static buffers.
- `moid_to_string_2(...)` is the recursive formatter that walks a mode graph and emits stropped keywords plus nested submodes.
- `pack_to_string(...)` serializes `PACK_T` member lists used by `STRUCT`, `UNION`, procedure parameter packs, and series/stowed modes.
- `find_indicant_global(TABLE_T *table, MOID_T *mode)` resolves a mode back to a defining indicant tag in enclosing symbol tables so named modes can print as their declared name.
- Core data structures are `MOID_T`, `PACK_T`, `TAG_T`, `TABLE_T`, `NODE_T`, and the global postulate list `A68(postulates)` used to break recursive self references.

## Control flow
- `a68_moid_to_string` selects a static output buffer, clamps requested width to `BUFFER_SIZE - 1`, clears the current postulate set, and delegates to `moid_to_string_2`.
- `moid_to_string_2` first handles null modes and recursive self references via `a68_is_postulated`.
- If an identifier context node is available and the mode is not standard, it tries to print a symbolic indicant name instead of expanding the full mode. When `indicant_value` is true, it prints `name = expanded-mode`.
- Standard and built-in modes are emitted through a long attribute-based dispatch, including stropping-sensitive spellings such as `SELF/self`, `LONG`, `SHORT`, and special predefined pseudo-modes.
- Compound modes recurse into `SUB(n)` or `PACK(n)`. `STRUCT`, `UNION`, and multi-argument `PROC` temporarily push the current mode into the postulate list before descending, then restore the previous postulate state afterward.
- Width tracking is pessimistic. If the remaining width is too small, the formatter emits abbreviated forms such as `..`, `REF ..`, `[] ..`, or placeholder comma skeletons for packs.

## Dependencies
- Includes `a68.h` and uses many parser/runtime macros such as `IS_REF`, `IS_ROW`, `DIM`, `SUB`, `PACK`, `NSYMBOL`, `NODE`, and standard mode globals like `M_STRING` or `M_VACUUM`.
- Uses `a68_bufcat` for bounded string assembly and `a68_strop_keyword` to adapt keyword spelling to the active stropping regime.
- Depends on postulate helpers such as `a68_make_postulate` and `a68_free_postulate_list` to avoid infinite recursion on self-referential modes.

## Integration points
- `a68-parser-debug.cc` uses `a68_moid_to_string` when dumping parse trees, mode lists, and module interfaces.
- Parser and semantic diagnostics can use the textual form of modes in error messages and consistency checks.
- Module import/export code relies on stable textual mode rendering for debug output and fallback labels.

## Risks
- The public API returns pointers into a fixed ring of eight static buffers; nested or heavily interleaved callers beyond that depth can overwrite earlier results.
- Width accounting subtracts `strlen(str)` after concatenation without independently guarding every append, so correctness depends on callers honoring conservative width checks.
- Recursive mode handling depends on correct postulate push/pop discipline. Any future path that recurses without updating postulates could loop on self-referential structures.
- Indicant lookup is lexical-table based and may print a name instead of structure; misleading names are possible if table associations are wrong.

## Test/build signals
- Direct build signal is successful compilation against `a68.h` mode macros and globals.
- Functional signals are visible indirectly through readable diagnostics, debug tree dumps, and `a68_dump_modes`/`a68_dump_moif` output.
- Good regression targets would cover stropping mode differences, truncation behavior, recursive `SELF` modes, named indicants, and mixed compound forms such as `PROC (REF STRUCT (...)) REF SELF`.
