# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/bf16/m256bf16/test_passing_m256.c

## Purpose
- Exercises bf16 m256 argument classification for __m256bf16 or related vector payloads, including register use and stack fallback cases.

## Important APIs/Data Structures
- The file relies on global register mirrors such as `iregs`, `fregs`, `xmm_regs`, `x87_regs`, stack-pointer snapshots like `rsp`, and wrappers `WRAP_CALL`/`WRAP_RET` supplied by the harness headers it includes.
- Argument/return validation is expressed through macros like `check_int_arguments`, `check_float16_arguments`, `check_m128_arguments`, `compare`, and related clear/reset helpers from `args.h`.
- Notable entry points in this file: `while`, `assert`, `WRAP_CALL`, `test_m256bf16_on_stack`, `=`, `test_too_many_m256bf16`, `do_test`.

## Control Flow
- The test constructs `__m256bf16` inputs, fills the expected SIMD register mirror, then runs both register-fit and overflow-to-stack scenarios. Stack cases are validated by comparing object addresses against the saved `rsp` baseline.

## Dependencies
- Direct includes: `stdio.h`, `bf16-ymm-check.h`, `args.h`.
- Runtime behavior depends on the shared register-snapshot harness declared in `args.h` and implemented by the matching `asm-support*.S` file for the same family or subdirectory.

## Integration Points
- This translation unit plugs into the `bf16 m256` runtime ABI harness through `do_test`/`main`, the register snapshot wrappers, and the family-specific check header that turns assertion failures into DejaGnu results.

## Risks
- These tests are tightly coupled to exact register-save layouts and stack offsets. Changes in prologue generation, wrapper conventions, or the assembly snapshot helpers can break the test even when the front-end C code still looks correct.
- Address-based stack assertions are brittle if the harness changes red-zone use, hidden arguments, or return-buffer conventions for the covered ABI mode.

## Test/Build Signals
- Primary signal is successful execution through the family harness: `do_test` completes, assertions stay quiet, and the header-provided `main` returns normally.
