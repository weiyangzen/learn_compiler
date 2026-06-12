# Research: sources/gcc/gcc/testsuite/jit.dg/test-bfloat16.c

## Purpose
This compile-only testcase verifies that libgccjit can create a global of type `bfloat16`, initialize it from a floating literal, and emit the expected object size and raw representation in assembler.

## Important APIs/Data Structures
- Custom `set_options` opts out of the default optimization settings.
- Uses `gcc_jit_context_get_type(ctxt, GCC_JIT_TYPE_BFLOAT16)`.
- Creates exported global `foo` and initializes it with `gcc_jit_context_new_rvalue_from_double(..., 3.1415)`.
- Dejagnu checks the assembler for the emitted `.value` payload and `.size foo, 2`.

## Control Flow
- `create_code` only builds a global definition and initializer.
- The harness compiles to assembler; there is no runtime execution.
- Post-build checks inspect output text for expected encoding details.

## Dependencies
- Depends on libgccjit exposing `GCC_JIT_TYPE_BFLOAT16` and backend support for the type.
- Uses `harness.h` file-output mode.

## Integration Points
- Tests a specialized scalar type at the API-to-backend boundary.
- Important for keeping newer type support from regressing even though few tests use it.

## Risks
- Raw encoding checks are backend-specific and can be sensitive to representation or assembler syntax changes.
- Type availability may differ by target/backend support level.

## Test/Build Signals
- Success requires the assembler file to exist, encode the expected 16-bit value, and report a 2-byte symbol size.
- This is a compile-time representation test, not a runtime numeric-accuracy test.
