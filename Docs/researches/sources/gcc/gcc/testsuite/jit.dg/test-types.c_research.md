# Research: sources/gcc/gcc/testsuite/jit.dg/test-types.c
## Purpose
Provides broad coverage for libgccjit’s builtin scalar, pointer, integer-width, floating, string, file-pointer, array, and compatibility APIs by populating a large host/JIT `struct zoo`.

## Important APIs/Data Structures
Host `struct zoo` contains pointers, bool, character types, signed/unsigned integer families, fixed-width integers, optional 128-bit integers, a sized-int type, float/double/long double, string pointer, `size_t`, and `FILE *`. `create_code` constructs matching JIT fields with `gcc_jit_context_get_type` and `gcc_jit_context_get_int_type`, then uses repeated field assignments through `gcc_jit_rvalue_dereference_field`.

## Control Flow
`create_code` builds the `zoo` struct type, emits exported `test_types(struct zoo *z)`, and stores representative values into every field. `verify_code` initializes a host `struct zoo` with junk bytes, calls the generated function, then checks every field value plus several reflection properties such as type compatibility, size reporting, and aligned-type compatibility.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, `<stdint.h>`, `<stdbool.h>`, `<immintrin.h>`, and host globals like `test_ptr`, `test_string`, and `stderr`.

## Integration Points
This is a large integration test joining type lookup, struct layout, pointer constant emission, numeric constant emission, optional target-dependent widths, and reflection APIs.

## Risks
Because it spans many independent type families, this file is a good detector for subtle ABI, layout, and reflection drift. Optional 128-bit and bfloat handling also make it target-configuration sensitive.

## Test/Build Signals
Signals are extensive runtime field checks, plus reflection checks on type compatibility and reported type sizes.
