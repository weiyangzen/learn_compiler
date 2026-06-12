# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-compare-exchange-5.c
## Purpose
- Validates 16-byte compare-exchange behavior when `__int128_t` is supported on the target.

## Important APIs/Data Structures
- Uses `__int128_t` globals and the same direct plus generic compare-exchange builtins as the smaller-width tests.
- Gated by `dg-require-effective-target int128`.

## Control Flow
- Executes the same semantic pattern as the other compare-exchange tests: success, failure with expected-value update, another success, weak failure, and final seq-cst success for both `_n` and generic forms.

## Dependencies
- Depends on effective-target support for 128-bit integers and either native or runtime-emulated 16-byte atomics.

## Integration Points
- Exercises the largest exact-size path supported by `libatomic_i.h` and can expose gaps in 16-byte CAS probing or lock fallbacks.

## Risks
- Availability is target-limited, so this path may receive less routine coverage than 1-8 byte operations.
- Passing does not distinguish between lock-free 16-byte CAS and lock-based emulation.

## Test/Build Signals
- The effective-target gate is the main build signal.
- Success confirms that both direct and generic 16-byte compare-exchange contracts are implemented.
