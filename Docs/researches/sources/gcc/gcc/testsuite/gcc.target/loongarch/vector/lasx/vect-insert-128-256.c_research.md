# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-insert-128-256.c

## Purpose
This compile-only test verifies the exact instruction sequences emitted for inserting a 128-bit subvector into the low or high half of a 256-bit LASX vector.

## Important APIs/Data Structures
- Wrappers `foo1` through `foo6` each isolate one insert builtin.
- Uses `check-function-bodies` with comment-embedded regexes.
- Key instructions are `xvld`, `vinsgr2vr.d`, `xvpermi.q`, and `xvst`.

## Control Flow
- Every function returns the result of one `__builtin_lasx_insert_128_*` call.
- DejaGnu validates the whole assembly body for each wrapper.

## Dependencies
- `<lasxintrin.h>`.
- LoongArch64 target restriction and LASX compile flags.

## Integration Points
- Codegen counterpart to `vect-insert-128-256-result.c`.
- Checks ABI-visible movement of a 128-bit argument into a 256-bit register result.

## Risks
- Exact body matching is intentionally strict and may fail on harmless backend refactors.
- The test enforces one preferred implementation shape.

## Test/Build Signals
- `check-function-bodies`.
- High insert uses `xvpermi.q ... 0x02`; low insert uses `0x30`.
- Compile-only.
