# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512fp16/m512h/test_passing_m512.c

## Purpose
This runtime ABI test checks how `AVX512FP16 m512h` vector arguments are passed when the call fits in registers and when the argument count overflows the register budget onto the stack. fp16 variants extend the same check to the half-precision vector types covered by `test_passing_m512.c`.

## Important APIs/Data Structures
Important items are the `values` snapshot struct, the helper functions `fun_check_passing_m512_8_values, fun_check_passing_m512h_8_values, fun_check_passing_m512_8_regs, fun_check_passing_m512h_8_regs, fun_check_passing_m512_20_values, fun_check_passing_m512h_20_values, fun_check_passing_m512_20_regs, fun_check_passing_m512h_20_regs`, the `compare` macro, and the generator macros such as `def_check_passing8` and `def_check_passing20`. The support globals `fregs`, `iregs`, and `num_fregs` model the expected register image before each wrapped call.

## Control Flow
The test fills arrays of vectors with recognizable lane values, stores those expectations into the local `values` struct, calls one helper that checks argument values, then clears and repopulates the expected register snapshot before calling another helper that checks register placement. It repeats the same pattern for the 8-argument all-register case and the 20-argument register-plus-stack overflow case.

## Dependencies
Dependencies include <stdio.h>, "avx512fp16-zmm-check.h", "args.h", the sibling `args.h`, the snapshot assembly helper, and the feature-check header that runs the suite only on suitable hardware.

## Integration Points
These files are the core argument-passing tests in each ABI directory. They validate both front-end argument classification and the support-layer modeling of register contents, which means they exercise nearly every moving part of the sub-suite at once.

## Risks
Because the tests compare raw vector memory and assume exact register counts, they are sensitive to ABI classification changes, stack layout details, and the correctness of the support macros. The 20-argument cases are especially brittle because they depend on where the overflow area begins.

## Test/Build Signals
The runtime signal is zero aborts and no printed failure labels. Structurally, the presence of separate value-check and register-check helpers, plus the explicit 8/20 argument sweeps, is the build-time signal that the intended ABI coverage is present.
