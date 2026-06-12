# Research: sources/gcc/gcc/tree-object-size.h

## Purpose
`tree-object-size.h` declares the shared interface and mode constants for GCC's object-size analysis. It is the small contract layer between `tree-object-size.cc` and any other code that wants to initialize caches, query builtin object sizes, or inspect declaration-based initial sizes.

## Important APIs/Data Structures
- `OST_SUBOBJECT`, `OST_MINIMUM`, `OST_DYNAMIC`, `OST_END`: bitwise object-size mode constants used to distinguish whole-object vs subobject bounds, minimum vs maximum semantics, and static vs dynamic computations.
- `init_object_sizes()` / `fini_object_sizes()`: lifecycle entry points for per-function object-size caches.
- `compute_builtin_object_size(tree, int, tree *)`: public query interface for `__builtin_object_size`-style evaluation.
- `decl_init_size(tree, bool)`: helper returning declaration size with flexible-array handling and minimum/maximum behavior differences.

## Control Flow
The header contains no implementation logic, but the API implies a standard usage pattern:
1. Initialize object-size state with `init_object_sizes`.
2. Query sizes for one of the `OST_*` modes via `compute_builtin_object_size`.
3. Optionally inspect declaration-level initial size with `decl_init_size`.
4. Tear down caches with `fini_object_sizes`.

The mode constants are composable bit flags rather than an enum with unrelated values, which matches the implementation's use of bit tests.

## Dependencies
- Depends on GCC tree types (`tree`) and on the implementation in `tree-object-size.cc`.
- The meaning of the modes is coupled to builtin-object-size semantics used elsewhere in GCC diagnostics and optimization.

## Integration Points
- Consumers in optimization or warning code can use the same object-size engine as the dedicated object-size pass.
- The header is also the canonical source of the mode encodings expected by builtin-folding code and pass logic.

## Risks
- Because the mode constants are bitwise, callers can form invalid combinations if they do not follow the expected range `< OST_END`.
- Mispaired `init_object_sizes`/`fini_object_sizes` calls can lead to stale cache state or leaks in long-running pass sequences.
- The API surface is intentionally small, so callers need outside knowledge about when the current function is in a valid SSA state for querying.

## Test/Build Signals
- Compile-time validation is mostly linkage and type consistency with `tree-object-size.cc`.
- Runtime validation comes from correct mode interpretation: subobject/whole-object, min/max, and dynamic/static callers should all get behavior matching builtin semantics.
- Regression tests that exercise both direct query users and pass-driven users provide the best confidence that the shared interface stays aligned with the implementation.
