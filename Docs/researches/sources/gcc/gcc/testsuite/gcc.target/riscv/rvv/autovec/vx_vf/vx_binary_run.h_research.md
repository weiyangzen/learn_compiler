# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx_binary_run.h

## Purpose
This header supplies the shared `main()` function for binary `vx_vf` runtime tests. Instead of duplicating the same execution loop in every `vx_vadd`, `vx_vand`, `vx_vdiv`, `vx_vaadd`, or `vx_vmax` source file, each driver defines a small macro contract and then includes this harness.

## Important APIs/Data Structures
- Expects `T`, `NAME`, `TEST_DATA`, `TEST_RUN`, and `N` to be defined by the includer before the header is parsed.
- Allocates `T out[N]` as the destination buffer for the generated binary kernel.
- Treats `TEST_DATA` as an array of `[][3][N]` records where `TEST_DATA[i][0][0]` is the scalar operand, `TEST_DATA[i][1]` is the input vector, and `TEST_DATA[i][2]` is the expected result.
- Uses `__builtin_abort()` as the failure mechanism.

## Control Flow
`main()` walks every test record, extracts the scalar and input pointers, calls `TEST_RUN(T, NAME, out, in, x, N)`, and then checks every lane against the expected vector. Any mismatch aborts immediately; otherwise the program returns `0` after all cases pass.

## Dependencies
This harness depends entirely on preprocessor state supplied by the including translation unit. It also depends on GCC builtins and on the dataset shape established by `vx_binary_data.h`.

## Integration Points
All listed binary run sources terminate by including this file after they have chosen the operation macro, dataset symbol, and invocation wrapper. That pattern makes the harness the final glue layer between a generated kernel body and GCC's DejaGnu `dg-do run` infrastructure.

## Risks
The include-order contract is strict: missing or inconsistent macro definitions will either fail compilation or produce a misleading test. The harness assumes `N > 0` and that the first element of the first row is the only scalar value that matters. It also only validates runtime values, so it does not by itself prove a particular RVV instruction selection happened.

## Test/Build Signals
The file has no local `dg-*` directives, but every including source builds it into a `dg-do run` test. A passing signal is simply process exit `0`; a failing signal is `__builtin_abort()` during per-lane comparison.
