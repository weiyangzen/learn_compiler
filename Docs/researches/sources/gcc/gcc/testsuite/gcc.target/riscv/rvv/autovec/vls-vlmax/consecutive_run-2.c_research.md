# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/consecutive_run-2.c

## Purpose
Runtime companion for the consecutive-slice gather test. It verifies that the included shuffle workers duplicate the intended consecutive region exactly.

## Important APIs/Data Structures
The file includes `assert.h` and uses its vector typedefs plus `assert` to compare every lane against explicit expected vectors.

## Control Flow
Each test case in `main` creates two input vectors, calls one shuffle worker, and confirms that the output contains the repeated consecutive slice encoded by the companion file's mask macros.

## Dependencies
Headers/includes: `assert.h`, `consecutive-2.c`. Key test options: `-O3 -mrvv-vector-bits=zvl`.

## Integration Points
The run and compile tests share the same implementation via direct inclusion, so semantic and code-generation coverage stay aligned.

## Risks
As with the compress run tests, the explicit expected vectors are easy to audit but must stay synchronized with any mask changes in the included source.

## Test/Build Signals
Test mode is `unspecified`. DejaGnu options: `-O3 -mrvv-vector-bits=zvl`. Scan/build signals: No explicit dg-final scan appears in the file.
