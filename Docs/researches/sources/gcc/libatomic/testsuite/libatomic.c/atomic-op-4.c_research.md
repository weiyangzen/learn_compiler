# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-op-4.c
## Purpose
- Validates 8-byte atomic arithmetic and bitwise read-modify-write operations across the same broad matrix as the smaller-width tests.

## Important APIs/Data Structures
- Uses `long long` globals `v`, `count`, `res`, and `init`.
- Exercises all add/sub/and/nand/xor/or atomic op builtins in fetch-before, fetch-after, and result-ignored forms.

## Control Flow
- Runs operation-specific helpers that assert return values and final storage updates under relaxed, consume, acquire, release, acq_rel, and seq-cst orders.

## Dependencies
- Depends on 8-byte read-modify-write support and the DejaGnu run harness.

## Integration Points
- Covers 8-byte template instantiations from `fop_n.c`, which may use exact hardware atomics or heavier fallbacks depending on the target.

## Risks
- Wider operations may fall back to locks on some platforms, but this test only checks the visible contract.

## Test/Build Signals
- Passing confirms correct 8-byte semantics across the full atomic op family.
