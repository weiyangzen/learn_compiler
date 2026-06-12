# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-op-2.c
## Purpose
- Repeats the comprehensive read-modify-write semantic checks of `atomic-op-1.c` for 2-byte `short` values.

## Important APIs/Data Structures
- Uses `short` globals `v`, `count`, `res`, and constant `init`.
- Exercises the same add/sub/and/nand/xor/or builtin families in fetch-before, fetch-after, and result-ignored styles.

## Control Flow
- Runs operation-specific helpers that verify return values and final storage contents across relaxed, consume, acquire, release, acq_rel, and seq-cst orders.
- `main` executes every helper and aborts on mismatch.

## Dependencies
- Depends on 2-byte read-modify-write support through inline atomics or libatomic's generated runtime functions.

## Integration Points
- Targets the 2-byte instantiations of the shared `fop_n.c` template and can reveal bugs in narrow-width CAS fallback logic.

## Risks
- Single-threaded semantics do not test lock-free progress or cross-thread ordering effects.

## Test/Build Signals
- Passing confirms 2-byte atomic op coverage for all major read-modify-write variants.
