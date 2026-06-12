# Research: sources/gcc/gcc/gencheck.cc

## Purpose
`gencheck.cc` generates `GCC_TREE_CHECK_H`, a header of `FOO_CHECK(t)` macros that wrap `TREE_CHECK (t, FOO)` for every unique tree code known to GCC.

## Important APIs/Data Structures
- `tree_codes[]`: array of tree-code symbol names built from `all-tree.def` through `DEFTREECODE`.
- `usage`: prints the one-line command synopsis.
- `main`: emits the generated include guard and the per-code macros.

## Control Flow
`main` accepts no arguments beyond the program name. After printing the generated-file banner and include guard, it iterates through `tree_codes[]`. For each code it performs an O(n^2) duplicate check against earlier entries because `all-tree.def` contains language-specific tree nodes and duplicate symbolic names are possible. Only the first occurrence of each symbol produces a `#define <SYM>_CHECK(t) TREE_CHECK (t, <SYM>)`. The file closes with `#endif`.

## Dependencies
- Build headers: `bconfig.h`, `system.h`, `coretypes.h`, `tm.h`.
- Tree-code source table: `all-tree.def`.
- Standard C string comparison through `strcmp`.

## Integration Points
- The generated header is part of GCC's tree checking infrastructure and gives convenient typed wrappers over `TREE_CHECK`.
- Because the table comes from `all-tree.def`, the generator stays aligned with core and language-specific tree-code inventories without manually maintained lists.

## Risks
- Duplicate elimination is linear-scan based and assumes exact string equality; it is fine for current table sizes but not optimized.
- The generator emits only one macro shape per symbol; if different front ends wanted different semantics for duplicate names, this file would not support that.
- There is no explicit stdout error checking at exit, unlike many newer GCC generators.

## Test/Build Signals
- Expected invocation is just `gencheck` with no extra args.
- Wrong CLI usage returns status 1 after printing `Usage: gencheck`.
- Successful build signal is the creation of a compilable `GCC_TREE_CHECK_H` containing macros for all unique tree codes.
