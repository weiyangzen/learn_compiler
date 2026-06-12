# Research: sources/gcc/gcc/testsuite/jit.dg/test-arrays.c

## Purpose
This runtime testcase validates normal fixed-size array type creation inside a struct, along with generated loops that index and populate the array.

## Important APIs/Data Structures
- Native `struct array_holder` with leading/trailing float sentinels around `m_ints[4]`.
- JIT struct field built using `gcc_jit_context_new_array_type`.
- Generated function `test_array(struct array_holder *ah)` or similarly named exported entrypoint that fills squares.
- Explicit control-flow blocks implement the loop.

## Control Flow
- The generated function initializes sentinel fields, zeroes loop index `i`, loops while `i < ARRAY_SIZE`, stores `i*i` into the array, increments `i`, then sets the trailing sentinel and returns.
- `verify_code` executes the function and checks both sentinels and each array element.

## Dependencies
- Depends on libgccjit array, struct, and block APIs plus `harness.h`.
- Uses host C layout as the runtime reference.

## Integration Points
- Baseline array testcase for the C API, complemented by the u64-size variant.
- Exercises array indexing through lvalues nested inside dereferenced struct fields.

## Risks
- Off-by-one errors in generated loop/control flow would corrupt sentinel fields, which is why those are included in the struct.
- Native/JIT layout mismatch would manifest as wrong sentinel or element values.

## Test/Build Signals
- Runtime success requires correct loop execution and intact surrounding fields.
- The sentinel checks make this a strong structural verification rather than a single-value smoke test.
