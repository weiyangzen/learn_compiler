# Research: sources/gcc/gcc/testsuite/jit.dg/test-pr66779.c
## Purpose
Regression test for PR jit/66779, which previously crashed during RTL expansion for certain machine modes when combining bitwise tests, equality comparisons, and logical-and.

## Important APIs/Data Structures
The generator helper `create_fn` parameterizes over many integral `enum gcc_jit_types`, creates bool locals `comp0` and `comp1`, and emits per-type exported functions such as `pr66779_int` and `pr66779_size_t`.

## Control Flow
For each requested integral type, `create_fn` builds a function that computes `(i & 0x40) != 0`, computes `(j == k)`, logically ANDs the two bools, and returns either `7` or `22`. `create_code` instantiates this pattern across signed, unsigned, short, int, long, long long, and `size_t`. `verify_code` sanity-checks the `int` variant on several input combinations.

## Dependencies
Depends on `libgccjit.h` and `harness.h`.

## Integration Points
This is both a multi-type coverage test and a regression harness for mode-to-type mapping inside the backend.

## Risks
The original failure mode was a compiler crash rather than wrong answers, so broad type coverage matters. The verifier only executes the `int` specialization, meaning other instantiations are compile-coverage only.

## Test/Build Signals
Signals are successful compilation of all generated variants and runtime correctness of the exported `pr66779_int` behavior on representative inputs.
