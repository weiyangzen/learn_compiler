# Research: sources/gcc/gcc/testsuite/jit.dg/test-accessing-bitfield.c

## Purpose
This runtime libgccjit test validates struct bitfield construction, field dereference, arithmetic, and assignment through generated code.

## Important APIs/Data Structures
- Native reference struct `bit_foo` with five bitfields of varying widths.
- JIT builders `gcc_jit_context_new_bitfield`, `gcc_jit_context_new_struct_type`, and `gcc_jit_rvalue_dereference_field`.
- Exported generated function `test_bitfield_access(struct bit_foo *f)`.
- `verify_code` loads the generated symbol and checks that `z` becomes `x + y`.

## Control Flow
- `create_code` constructs the JIT struct type, then builds a function that computes `f->x + f->y` and assigns it to `f->z`.
- `verify_code` initializes a native `bit_foo`, calls the generated function, and asserts the modified field value.

## Dependencies
- Depends on libgccjit and the shared runtime assertions in `harness.h`.
- Assumes GCC and the host C compiler agree on the bitfield layout of the native reference struct.

## Integration Points
- Exercises the bridge between libgccjit type construction and native C ABI layout.
- Important for documentation/examples because it covers non-trivial field kinds, not just plain ints.

## Risks
- Bitfield layout is ABI-sensitive; cross-target behavior can vary.
- The test only checks one assignment pattern, so it is precise but narrow.

## Test/Build Signals
- Runtime success requires correct code generation plus layout agreement.
- The `CHECK_VALUE(tmp.z, 12)` assertion is the concrete pass signal.
