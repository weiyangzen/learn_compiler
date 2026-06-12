# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512fp16/test_passing_floats.c

## Purpose
- Exercises avx512fp16 argument classification for scalar floating-point types, including register exhaustion and forced stack passing.

## Important APIs/Data Structures
- The file relies on global register mirrors such as `iregs`, `fregs`, `xmm_regs`, `x87_regs`, stack-pointer snapshots like `rsp`, and wrappers `WRAP_CALL`/`WRAP_RET` supplied by the harness headers it includes.
- Argument/return validation is expressed through macros like `check_int_arguments`, `check_float16_arguments`, `check_m128_arguments`, `compare`, and related clear/reset helpers from `args.h`.
- Notable entry points in this file: `WRAP_CALL`, `test_float16_on_stack`, `test_too_many_float16`, `test_floats_on_stack`, `test_too_many_floats`, `test_doubles_on_stack`, `test_too_many_doubles`, `test_long_doubles_on_stack`, `test_too_many_long_doubles`, `test_float128s_on_stack`.

## Control Flow
- The file defines per-scenario helpers for in-register and on-stack cases, primes the expected register images, calls each checker via `WRAP_CALL`, and verifies stack-slot addresses when the floating register budget is intentionally exceeded.

## Dependencies
- Direct includes: `avx512fp16-xmm-check.h`, `defines.h`, `macros.h`, `args.h`.
- Runtime behavior depends on the shared register-snapshot harness declared in `args.h` and implemented by the matching `asm-support*.S` file for the same family or subdirectory.

## Integration Points
- This translation unit plugs into the `avx512fp16` runtime ABI harness through `do_test`/`main`, the register snapshot wrappers, and the family-specific check header that turns assertion failures into DejaGnu results.

## Risks
- These tests are tightly coupled to exact register-save layouts and stack offsets. Changes in prologue generation, wrapper conventions, or the assembly snapshot helpers can break the test even when the front-end C code still looks correct.
- Address-based stack assertions are brittle if the harness changes red-zone use, hidden arguments, or return-buffer conventions for the covered ABI mode.

## Test/Build Signals
- Primary signal is successful execution through the family harness: `do_test` completes, assertions stay quiet, and the header-provided `main` returns normally.
