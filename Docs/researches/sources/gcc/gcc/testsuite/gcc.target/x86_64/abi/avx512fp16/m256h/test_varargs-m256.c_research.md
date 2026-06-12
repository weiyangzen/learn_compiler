# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512fp16/m256h/test_varargs-m256.c

## Purpose
This runtime ABI test checks variadic passing rules for `AVX512FP16 m256h` vectors. It verifies both the fixed arguments that should live in vector registers and the overflow variadic arguments that should be recovered from the stack after the return-address slot.

## Important APIs/Data Structures
Important items are the `values` struct, the variadic helper `fun_check_passing_m256_varargs`, the `compare` and `def_check_int_passing_varargs` macros, and the builtins `__builtin_frame_address` and `__builtin_return_address` used to locate stack-passed arguments.

## Control Flow
The test seeds ten expected vectors, clears the snapshot state, preloads the register model for the first four arguments, and then invokes the variadic helper through `WRAP_CALL`. Inside the helper, the code verifies the first four values directly from named parameters, walks the frame to the return address, advances one slot, and then checks the remaining six arguments as stack payloads before comparing the saved vector registers.

## Dependencies
Dependencies include <stdio.h>, "avx512fp16-ymm-check.h", "args.h", the snapshot support layer, and the feature-check header. The correctness of the test also depends on the compiler honoring the expected frame-address and return-address builtins.

## Integration Points
This file is the strongest end-to-end ABI test in the directory because it touches fixed argument classification, variadic overflow-area layout, wrapper-mediated register capture, and raw stack inspection in one place.

## Risks
The frame-walking logic assumes a conventional frame layout and can be upset by aggressive optimization or target-specific calling-convention nuances. It is also tightly coupled to the number of named vector arguments before the ellipsis.

## Test/Build Signals
A passing run leaves `failed` at zero and avoids `abort()`. The explicit stack walk and register comparisons are the strongest evidence that the test is checking the ABI surface it claims to cover.
