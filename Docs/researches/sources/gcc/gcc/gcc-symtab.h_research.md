# Research: sources/gcc/gcc/gcc-symtab.h

## Purpose
`gcc-symtab.h` is a narrow declaration header exposing one symbol-table-related function from `symtab.cc` under a filename that avoids colliding with libcpp’s own `symtab.h`.

## Important APIs/data structures
- The only exported API is `extern void change_decl_assembler_name (tree, tree);`, which updates the assembler-visible name attached to a declaration.

## Control flow
- There is no runtime logic in the header. Preprocessor control flow is limited to the include guard `GCC_SYMTAB_H`.

## Dependencies
- The declaration depends on the GCC `tree` type being available from earlier includes.

## Integration points
- Included by GCC components that need to rename declarations at the symbol-table layer without including the full `symtab.cc` implementation.
- The file comment documents the naming workaround: it stands in for what would otherwise be `symtab.h`.

## Risks
- The declaration is intentionally minimal, so callers must know the semantic contract from the implementation site; misuse is easy if the function signature changes without coordinated updates.
- Since the header relies on prior availability of `tree`, include-order mistakes can surface as compile errors.

## Test/build signals
- Build success for users of `change_decl_assembler_name` is the main signal.
- There are no tests or runtime diagnostics in this header itself.
