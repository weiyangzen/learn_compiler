# Research: sources/gcc/gcc/testsuite/jit.dg/test-switch.c
## Purpose
Exercises libgccjit switch construction with range cases, singleton cases, negative ranges, and default handling.

## Important APIs/Data Structures
Uses `gcc_jit_context_new_case`, `gcc_jit_block_end_with_switch`, and five destination blocks representing the default path and four case ranges. Host helper `c_test_switch` mirrors the intended semantics.

## Control Flow
`create_code` emits exported `test_switch(int x)`, creates four `gcc_jit_case` objects for `0...5`, `25...27`, `-42...-17`, and `40`, dispatches via `end_with_switch`, and returns constants from each case block. `verify_code` runs the generated function for every integer from `-255` to `254` and compares against the host switch implementation.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and standard headers.

## Integration Points
This is direct coverage for libgccjit’s switch-case abstraction, especially range cases that are more specialized than ordinary `if` chains.

## Risks
Range lowering, signed comparison handling, and dispatch correctness are all under test. The exhaustive comparison loop makes this stronger than a spot-check.

## Test/Build Signals
The runtime signal is exhaustive agreement with `c_test_switch` over a 510-value input domain.
