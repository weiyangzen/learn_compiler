# Research: sources/gcc/gcc/sync-builtins.def

## Purpose
`sync-builtins.def` is a macro-driven builtin catalog for GCC's legacy `__sync_*` intrinsics and the newer `__atomic_*` family. It is declarative rather than executable: the file enumerates builtin names, enum IDs, type signatures, and attribute sets so other definition sites can include it with a suitable `DEF_SYNC_BUILTIN` macro.

## Important APIs/data structures
- The sole interface is repeated `DEF_SYNC_BUILTIN(ENUM, NAME, TYPE, ATTRS)` invocations.
- The catalog is organized into overloaded `_N` front forms and concrete width-specialized `_1`, `_2`, `_4`, `_8`, `_16` variants.
- Covered legacy groups include:
- `__sync_fetch_and_*`
- `__sync_*_and_fetch`
- compare-and-swap, lock test-and-set, lock release, and `__sync_synchronize`
- Covered atomic groups include:
- `__atomic_test_and_set`, `__atomic_clear`
- exchange/load/compare_exchange/store
- arithmetic/bitwise fetch and post-fetch forms
- lock-free queries and fence operations
- floating-point exception helper `__atomic_feraiseexcept`
- Type signatures are encoded through predeclared builtin-type macros such as `BT_FN_I4_VPTR_I4` and attribute bundles such as `ATTR_NOTHROWCALL_LEAF_LIST`.

## Control flow
- There is no runtime control flow in this file. Its "execution" is preprocessor inclusion by another definition file, typically one that wants to populate builtin enums/tables.
- The naming convention itself captures resolution flow:
- User-facing overloaded `_N` entries exist as generic forms.
- Front-end or builtin-resolution code maps those to width-specific implementations and applies any required casts.
- The file's sequence groups related builtins together, which makes it a source of truth for table generation rather than logic.

## Dependencies
- Requires the includer to define `DEF_SYNC_BUILTIN`.
- Assumes builtin type macros (`BT_FN_*`) and attribute macros (`ATTR_*`) are already in scope, usually via GCC builtin-definition infrastructure.
- Closely related to `builtins.def` and GCC's builtin registration code, though this file itself remains purely declarative.

## Integration points
- Included by GCC builtin-definition machinery to generate enum values, names, type tables, and attribute tables for synchronization intrinsics.
- Front ends and middle-end expansion code rely on the identifiers declared here to recognize and lower atomic/synchronization operations.
- Target support and libatomic/libgcc fallback code implicitly depend on this catalog being complete and internally consistent.

## Risks
- Because the file is declarative and repetitive, copy/paste mistakes in enum names, types, or width variants are easy to introduce and hard to notice without generated-table checks.
- The overloaded `_N` forms must stay aligned with the set of concrete width-specialized forms or builtin resolution can drift.
- Attribute mismatches here can affect optimization, exception modeling, or callgraph properties across all users of a builtin family.

## Test/build signals
- Successful compilation of builtin tables is the first signal: malformed macro rows typically fail fast during preprocessing or table generation.
- Regression tests for atomic builtins across widths, lock-free queries, and fence semantics are the real behavioral checks.
- Since the file contains both legacy `__sync_*` and modern `__atomic_*` entries, compatibility tests should cover both families to catch omissions or signature drift.
