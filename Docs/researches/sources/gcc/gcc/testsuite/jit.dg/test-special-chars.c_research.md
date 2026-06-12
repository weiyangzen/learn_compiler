# Research: sources/gcc/gcc/testsuite/jit.dg/test-special-chars.c
## Purpose
Checks that function names containing configured special characters are accepted by libgccjit.

## Important APIs/Data Structures
Uses `gcc_jit_context_set_str_option` with `GCC_JIT_STR_OPTION_SPECIAL_CHARS_IN_FUNC_NAMES` to allow `$.`, then emits exported function `name$with.special_chars`.

## Control Flow
`create_code` sets the allowed special-character option, constructs a void function with those characters in its name, emits an empty block, and returns. `verify_code` only checks that compilation succeeded.

## Dependencies
Depends on `libgccjit.h` and `harness.h`.

## Integration Points
This targets parser/name-validation behavior at the API boundary rather than emitted semantics.

## Risks
Name-validation policy changes can reject symbols that were previously allowed. Because the function is never looked up by name in verification, the test mainly ensures construction and compilation succeed.

## Test/Build Signals
The signal is non-null compile result with no runtime symbol execution required.
