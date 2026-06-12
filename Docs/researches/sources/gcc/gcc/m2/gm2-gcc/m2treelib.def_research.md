# Research: sources/gcc/gcc/m2/gm2-gcc/m2treelib.def

## Purpose
`m2treelib.def` is the Modula-2 definition module for the low-level tree helper library in `m2treelib.cc`.

## Important APIs/data structures
- Defines `tree_code = INTEGER` as the Modula-2-side stand-in for GCC `enum tree_code`.
- Exposes set-access helpers, call builders, `build_modify_expr`, `do_jump_if_bit`, and `nCount`.
- Uses GCC `tree` and `location_t` plus raw `ADDRESS` labels.

## Control flow
- No executable logic is present.
- The interface exposes low-level primitives rather than high-level language constructs, so callers are expected to orchestrate their own lowering sequences.

## Dependencies
- Depends on `m2treelib.cc` implementation and compatible enum/integer mapping for `tree_code`.

## Integration points
- Lets Modula-2 code participate directly in low-level set and call tree construction when needed.
- Complements `m2statement.def` by exposing primitives rather than statement-level wrappers.

## Risks
- `tree_code` as plain `INTEGER` loses enum safety.
- The interface is easy to misuse because many procedures rely on subtle invariants such as lvalue-ness, const-ness, or matching field numbers.

## Test/build signals
- Build signal is successful Modula-2 FFI generation.
- Runtime signal is correct creation of GCC tree nodes and set accesses.
