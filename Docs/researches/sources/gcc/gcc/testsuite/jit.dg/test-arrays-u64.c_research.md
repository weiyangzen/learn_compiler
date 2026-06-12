# Research: sources/gcc/gcc/testsuite/jit.dg/test-arrays-u64.c

## Purpose
This runtime testcase verifies `gcc_jit_context_new_array_type_u64`, ensuring large-width array-size APIs behave correctly when embedded inside a struct and accessed through generated loops.

## Important APIs/Data Structures
- Native reference `struct array_holder2` with `m_before`, `m_ints[4]`, and `m_after`.
- JIT struct fields include an array field built with `gcc_jit_context_new_array_type_u64`.
- Generated function `test_array_u64(struct array_holder2 *ah)`.
- Loop blocks `initial`, `loop_test`, `loop_body`, and `final` populate squares into the array.

## Control Flow
- The generated function writes `m_before = 4`, loops `i` from 0 to 3, stores `i*i` into `m_ints[i]`, then writes `m_after = 2`.
- `verify_code` calls the generated function on a native struct and checks every field and element.

## Dependencies
- Depends on libgccjit array and control-flow APIs plus `harness.h`.
- Uses host-native struct layout for verification.

## Integration Points
- Specifically covers the u64-sized array-construction entrypoint rather than the default int-sized version.
- Pairs naturally with `test-arrays.c` to compare the two array-type constructors.

## Risks
- Size-type mismatches between API entrypoints can be subtle and only show up for larger or boundary values.
- Layout compatibility between JIT and native struct representation remains essential.

## Test/Build Signals
- Runtime assertions on sentinel fields and all four array elements are the pass signal.
- Because both surrounding float fields are checked, the test also guards against misalignment or wrong array extent.
