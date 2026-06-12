# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-op-3.c
## Purpose
- Performs the same comprehensive atomic op verification as the smaller-width tests, but on 4-byte `int` values.

## Important APIs/Data Structures
- Uses `int` globals `v`, `count`, `res`, and `init`.
- Calls all add/sub/and/nand/xor/or direct atomic op builtins in multiple result forms.

## Control Flow
- Tests fetch-before and fetch-after return conventions, then verifies final state when the return value is ignored.
- The helper suite is run linearly from `main`.

## Dependencies
- Depends on the 4-byte instantiations of the `fop_n.c`-generated runtime or inline compiler support.

## Integration Points
- Hits one of the most performance-critical widths for atomic arithmetic and bitwise operations.

## Risks
- Does not exercise the generic by-size API; it is focused on direct typed builtins only.

## Test/Build Signals
- Passing indicates correct 4-byte read-modify-write semantics for all listed operations and memory orders.
