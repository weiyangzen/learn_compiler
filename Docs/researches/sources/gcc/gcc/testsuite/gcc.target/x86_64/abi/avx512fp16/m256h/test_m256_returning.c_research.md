# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512fp16/m256h/test_m256_returning.c

## Purpose
This runtime ABI test checks how `AVX512FP16 m256h` vector values are returned from functions. It verifies that the return register contents captured by `snapshot_ret` match an expected vector bit pattern exactly, including the half-precision variants in the fp16 sub-suites.

## Important APIs/Data Structures
Important interfaces are the returning functions `fun_test_returning___m256, fun_test_returning___m256h`, the snapshot wrapper `WRAP_RET`, the register-storage union from `args.h`, and the `memcmp`-based comparison against expected values. The global `volatile_var` is incremented in the helper functions to keep the calls observable.

## Control Flow
The test initializes an expected vector, redirects the target function call through `WRAP_RET`, stores the captured return value into a union slot, and compares the raw bytes of expected and observed results. If any comparison fails, it prints a label and aborts.

## Dependencies
Dependencies include <stdio.h>, "avx512fp16-ymm-check.h", "args.h", the companion `args.h` and `asm-support` pair, and the feature-gating header that provides `main`/`do_test`.

## Integration Points
The file validates the end of the ABI path rather than argument passing: compiler-generated return-value code must place the result in the register bank modeled by the surrounding support headers, and `snapshot_ret` must preserve that state accurately.

## Risks
The test uses raw `memcmp` on vector objects, so any padding or representation surprises would surface as failures. It is also sensitive to host ISA availability and to the correctness of the snapshot wrapper itself.

## Test/Build Signals
The executable aborts on the first mismatch. A successful run requires the feature gate to enable execution and every bytewise vector comparison to pass.
