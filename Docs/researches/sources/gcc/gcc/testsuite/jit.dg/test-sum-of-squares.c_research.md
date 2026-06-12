# Research: sources/gcc/gcc/testsuite/jit.dg/test-sum-of-squares.c
## Purpose
Builds a simple loop-based integer kernel and simultaneously verifies dump-capture support for a multi-instance optimization pass.

## Important APIs/Data Structures
Uses exported `loop_test(int n)` with locals `i` and `sum`, plus `gcc_jit_context_enable_dump` to capture `"tree-vrp1"` output into `dump_vrp1`. The generated CFG uses explicit initial, condition, body, and exit blocks.

## Control Flow
`create_code` enables the VRP1 dump, emits a for-loop equivalent that accumulates `i * i` while `i < n`, and returns `sum`. `verify_code` runs `loop_test(10)`, expects `285`, then checks that the captured dump buffer exists and contains the function name before freeing it.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and `string.h`.

## Integration Points
This integrates generated code execution with optimizer-pass dump capture, which is unusual compared with the rest of the directory.

## Risks
The dump format is intentionally treated loosely, but the API must still deliver the right pass output buffer for a pass with multiple instances. Loop generation and integer arithmetic are secondary semantic coverage.

## Test/Build Signals
Signals are runtime correctness of the sum-of-squares result and presence/content of the captured `tree-vrp1` dump buffer.
