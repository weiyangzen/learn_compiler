# Research: sources/gcc/gcc/c/c-lang.h

## Purpose
`c-lang.h` defines C-frontend-specific GC-managed language data attached to GCC tree nodes and per-function compilation state. It is primarily a type-definition header that extends generic C-family infrastructure with storage for record/enum metadata, nested-function state, and OpenMP pragma context stacks.

## Important APIs/data structures
- `struct sorted_fields_type`
  - Compact sorted field array for `RECORD_TYPE`.
  - Uses GTY metadata with a variable-length `elts` array.
- `struct lang_type`
  - `s`: sorted field cache for records.
  - `enum_min` / `enum_max`: cached bounds for `ENUMERAL_TYPE`.
  - `maybe_objc_info info`: Objective-C-only payload gated by `c_dialect_objc()`.
- `struct lang_decl`
  - Currently a placeholder with `char dummy;`.
- `struct language_function`
  - Extends `c_language_function base`.
  - Tracks statement parsing state (`x_in_statement`), switch stack, argument info, named loop structures, and return-analysis flags.
- OpenMP attribute/context carriers:
  - `struct c_omp_declare_target_attr`
  - `struct c_omp_begin_assumes_data`
  - `struct c_omp_declare_variant_attr`
- Global GTY-managed vectors:
  - `current_omp_declare_target_attribute`
  - `current_omp_begin_assumes`
  - `current_omp_declare_variant_attribute`

## Control flow
This header has no executable control flow, but it defines the data flow contracts used elsewhere:
- `lang_type` is attached to type nodes and lets semantic code cache sorted-field lookup state and enum bounds.
- `language_function` snapshots C frontend state needed while compiling the current function, including nested-function save/restore support described in the comments.
- The OpenMP vectors model active pragma scopes so attribute attachment code can push/pop context while parsing nested directives.

## Dependencies
- Includes `c-family/c-common.h`, which supplies `tree`, `vec`, `c_language_function`, `decl_tree_map`, `c_switch`, `c_arg_info`, and GTY macros.
- Objective-C conditional storage relies on `c_dialect_objc()` and comments reference `objc/objc-act.h` for the meaning of `objc_info`.
- GCC garbage collection and PCH support depend on the detailed `GTY` annotations throughout the structs.

## Integration points
- Tree node layout for the C frontend depends on `lang_type` and `lang_decl`; other frontend code accesses these via macros/helpers generated from GCC’s tree definitions.
- Record layout and field lookup code can use `sorted_fields_type` as a size-efficient sorted cache rather than a tree list.
- Return analysis, switch handling, argument processing, and named-loop management within function parsing all feed into `language_function`.
- OpenMP pragma parsing and attribute synthesis use the exported vectors to apply implicit attributes across scoped regions such as `declare target`, `begin assumes`, and `declare variant`.
- Because Objective-C payload is embedded conditionally in `lang_type`, the same header supports both pure C and ObjC builds.

## Risks
- The structs are part of GCC’s GC-scanned object model; changes to fields or GTY annotations can break garbage collection, PCH support, or serializer expectations.
- `lang_decl` is intentionally empty; downstream code must not assume additional per-declaration state exists for C.
- Several pointers/vectors in `language_function` are marked `GTY((skip))`, so lifetime and save/restore semantics are manual and could become fragile if ownership changes.
- The Objective-C union relies on `c_dialect_objc()` controlling allocation shape correctly; misuse would create layout or access hazards across language modes.

## Test/build signals
- Primary build signal is successful GTY generation and compilation of users of these structures.
- Runtime signal comes indirectly from correct field lookup behavior, enum bound tracking, nested-function state restoration, and OpenMP scoped-attribute handling.
- Regressions would likely surface in parser/semantic tests rather than in this header directly, especially around nested functions, Objective-C interop, and OpenMP pragmas.
