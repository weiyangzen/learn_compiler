# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-12.c

## Purpose
This file extends the repeated-half idea to asymmetric but still highly structured constants. The nine literals often pair a dense upper half with a sparser lower half, which makes them good candidates for "build pieces then `or` them together" synthesis on baseline `rv64gc`.

## Important APIs/Data Structures
The file defines nine `foo_<hex>()` functions. The scan regex is `add|addi|bseti|li|pack|ret|sh1add|sh2add|sh3add|slli|srli|xori|or`, with expected total `45`. The explicit addition of `or` compared with `synthesis-11.c` is the key structural clue: these constants are expected to be assembled from subresults rather than duplicated exactly.

## Control Flow
Each function is branch-free and returns one literal. At backend level, GCC is expected to form at least two partial values, align them, and merge them with `or` or equivalent logic. The aggregate assertion keeps the test stable while still enforcing a compact synthesis budget.

## Dependencies
Dependencies are baseline RV64GC support, GCC's immediate formation logic, and DejaGnu compile scanning. The test also inherits the global choice to skip all optimization modes except the intended one.

## Integration Points
This file interacts with constant splitting and merge heuristics, especially when the upper and lower halves are related but not equal. It complements `synthesis-11.c` by covering the next tier of structure that cannot be handled by simple half duplication.

## Risks
Because the file checks only the overall count, it does not prove that `or` was used in every intended case. The constants are handpicked examples, so backend changes that help or hurt nearby patterns may not be represented.

## Test/Build Signals
Compile-only test for RV64, excluding `riscv_abi_e`, using `-march=rv64gc`. The final assembler regex must match exactly `45` instructions from the approved set, including `or`.
