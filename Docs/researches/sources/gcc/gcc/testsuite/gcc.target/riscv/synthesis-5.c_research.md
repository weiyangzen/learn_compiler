# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-5.c

## Purpose
This file tests a mid-sized family of structured RV64 constants whose names show systematic progression, such as `0x80180001000`, `0x100180002000`, and related shifted variants. With 139 leaf functions, it targets repeated synthesis motifs that likely benefit from `sh*add` plus bit-set operations under `rv64gcb`.

## Important APIs/Data Structures
The source is effectively a table of 139 literal-return functions. The values are organized into clusters with common low fields and moving upper fields, which makes the file act like a parameterized test set even though it is written as raw C. The harness uses one regex count over `add|addi|bseti|li|ret|sh1add|sh2add|sh3add|slli`, expecting `556`.

## Control Flow
The C control flow is flat: one return per function. Backend-wise, GCC must repeatedly synthesize related constants and ideally reuse the same efficient construction strategy across the family. The test does not lock down the exact sequence per function; it only constrains the aggregate number of selected instructions.

## Dependencies
Dependencies include DejaGnu, RV64 target support, the `rv64gcb` ISA, and the RISC-V constant-expansion passes. The optimization filters are part of the test contract because they remove mode-dependent noise from the final assembler totals.

## Integration Points
This file integrates with the backend's immediate-materialization cost model. It is especially relevant where constants can be formed by combining shifted subresults rather than naively emitting a longer `li` sequence. Interactions with peephole optimization and instruction combining also matter because those can alter the final mix of `add` versus `sh*add`.

## Risks
Aggregate counting again means regressions can cancel out improvements elsewhere. The generated constants are systematic but not self-documenting, so future maintainers must infer the intended shape family from the literals. If the backend starts using a new instruction outside the regex, the test may fail even for a beneficial change.

## Test/Build Signals
Compile-only test for non-`riscv_abi_e` RV64 targets. ISA string is `-march=rv64gcb`. The key signal is a final assembler count of `556` across the approved instruction set.
