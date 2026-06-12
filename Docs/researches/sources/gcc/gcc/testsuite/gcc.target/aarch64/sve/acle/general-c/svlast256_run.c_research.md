# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/svlast256_run.c

## Purpose
Provides the 256-bit runtime harness for the macro-generated `svlast` family.

## Important APIs/Data Structures
Local entry points: `main`.
Header surface: `svlast.c`.

## Control Flow
Like the 128-bit harness, it includes `svlast.c`, defines expected scalar results for each generated function under a 256-bit vector length, and aborts on any mismatch after expanding `ALL_POS()`.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `svlast.c` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-O3 -msve-vector-bits=256 -std=gnu99`.

## Integration Points
This file ties the compile-time code-generation test in `svlast.c` to an end-to-end runtime validation on `aarch64_sve256_hw`.
The report target is also coupled to neighboring tests because `svlast128_run.c` and `svlast256_run.c` textual-include `svlast.c` rather than linking against a separate object.

## Risks
All expected values are vector-length specific, so the file is intentionally coupled to `-msve-vector-bits=256` and corresponding hardware support.

## Test/Build Signals
Explicit options: -O3 -msve-vector-bits=256 -std=gnu99.
Runtime success is defined by not reaching `__builtin_abort()` in the generated validation loop.
