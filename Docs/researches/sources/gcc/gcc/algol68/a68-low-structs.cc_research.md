# Research: sources/gcc/gcc/algol68/a68-low-structs.cc

## Purpose
This file defines how SKIP is materialized for Algol 68 structured modes. Instead of a scalar placeholder, it builds a fieldwise constructor that recursively applies SKIP to each member mode.

## Important APIs/Data Structures
`a68_get_struct_skip_tree(MOID_T *m)` is the single exported routine.
It walks `PACK(m)` to enumerate Algol 68 fields and `TYPE_FIELDS(CTYPE(m))` to enumerate the parallel GCC struct fields.
It accumulates constructor elements in `vec<constructor_elt, va_gc>`.

## Control Flow
The function iterates the Algol 68 field pack and GCC field chain in lockstep.
For each member it appends `a68_get_skip_tree(MOID(elem))` to the constructor under the corresponding GCC field.
It then returns `build_constructor(CTYPE(m), ve)`.

## Dependencies
This code depends on the mode pack layout being kept in the same order as the generated GCC struct fields.
It also depends on recursive SKIP helpers in other files, because nested refs, rows, unions, or scalar members are all delegated through `a68_get_skip_tree`.

## Integration Points
`a68_low.cc` calls this file when `a68_get_skip_tree` sees `STRUCT_SYMBOL`.
The constructor it returns is used by declaration initialization, default values in clauses, and union SKIP generation when a struct alternative is selected.

## Risks
The correctness of the lockstep walk is structural: if pack ordering and `TYPE_FIELDS` ordering diverge, the constructor will silently initialize the wrong fields.
The function asserts only that a GCC field exists; it does not verify the overall field count matches the mode pack length.

## Test/Build Signals
The internal `gcc_assert(field != NULL_TREE)` provides a basic structural sanity check during compilation.
Successful lowering of structs with nested row/ref/union members is the practical signal that recursive SKIP construction still lines up with type layout.

