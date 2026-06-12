# Research: sources/gcc/gcc/testsuite/jit.dg/test-switch.cc
## Purpose
Provides C++ binding coverage for switch construction with the same range-case semantics as the C API version.

## Important APIs/Data Structures
Uses `gccjit::context`, `gccjit::function`, `gccjit::block`, `gccjit::case_`, and wrapper helpers like `new_case` and `end_with_switch`. Host helper `c_test_switch` remains the semantic oracle.

## Control Flow
`create_code` builds `test_switch(int x)` with wrapper objects, populates a `std::vector<gccjit::case_>` for the four case ranges, emits the switch, and returns constants from each block. `verify_code` resolves the function and compares its output against the host switch for all values from `-255` to `254`.

## Dependencies
Depends on `libgccjit++.h`, `harness.h`, and standard headers.

## Integration Points
This is the C++-binding mirror of the switch coverage, verifying that the wrapper layer correctly transports switch cases and destination blocks.

## Risks
The wrapper layer could mishandle vector ownership or case translation even if the C API path works. Exhaustive runtime comparison makes that visible.

## Test/Build Signals
The runtime signal is exhaustive agreement with the host `c_test_switch` implementation over the same 510-value range.
