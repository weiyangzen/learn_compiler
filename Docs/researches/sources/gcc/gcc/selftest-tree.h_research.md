# Research: sources/gcc/gcc/selftest-tree.h

## Purpose
This header exposes a small tree-specific helper for selftests that need to fabricate a function declaration node. It keeps common tree-construction boilerplate out of individual tests.

## Important APIs/data structures
- `make_fndecl(tree return_type, const char *name, vec<tree> &param_types, bool is_variadic = false)`: constructs a `FUNCTION_DECL`-like tree using a return type, name, parameter type vector, and optional variadic marker.
- Uses GCC `tree` nodes and `vec<tree>` as the primary data structures.

## Control flow
- The file is declarative only: callers assemble parameter types, call `make_fndecl`, and use the resulting tree in other tests.
- Lifetime and ownership follow normal GCC tree allocation rules rather than explicit teardown in this header.

## Dependencies
- Depends on selftest code being enabled via `CHECKING_P`.
- Assumes inclusion into translation units that already have GCC tree types available.

## Integration points
- Intended for tree/gimple/diagnostic selftests that need a stable function identity without involving a full frontend parse.
- Pairs naturally with path or diagnostic tests that need `tree`-based logical locations.

## Risks
- Synthetic declarations can diverge from frontend-produced declarations if helper behavior is not updated alongside tree semantics.
- Tests using incomplete or unrealistic parameter lists may pass while masking integration problems with real frontend output.

## Test/build signals
- Selftest-only surface under `CHECKING_P`.
- The narrow API suggests it is support infrastructure consumed by multiple tree-oriented unit tests rather than a standalone test file.
