# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-op-5.c
## Purpose
- Extends the comprehensive direct atomic op coverage to 16-byte `__int128_t` values on targets that support them.

## Important APIs/Data Structures
- Uses `__int128_t` globals `v`, `count`, `res`, and `init`.
- Guarded by `dg-require-effective-target int128` and exercises the full add/sub/and/nand/xor/or builtin set.

## Control Flow
- Verifies fetch-before returns, fetch-after returns, and result-ignored final states across all major memory orders for each operation family.
- `main` executes the entire helper suite sequentially.

## Dependencies
- Depends on `int128` target support and functioning 16-byte atomic read-modify-write implementations.

## Integration Points
- Exercises the largest-width instantiation of the `fop_n.c` template and is especially relevant for 16-byte CAS or lock-fallback correctness.

## Risks
- This path can receive less routine platform coverage, and passing does not distinguish lock-free from lock-based implementation.

## Test/Build Signals
- Effective-target gating plus successful execution confirm that 16-byte atomic op entry points behave correctly.
