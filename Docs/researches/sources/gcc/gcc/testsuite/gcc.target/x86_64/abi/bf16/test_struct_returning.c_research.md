# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/bf16/test_struct_returning.c

## Purpose
- Provides a broad regression matrix for struct return classification in the bf16 harness, including edge cases that cross integer, SSE, and memory return classes.

## Important APIs/Data Structures
- The file relies on global register mirrors such as `iregs`, `fregs`, `xmm_regs`, `x87_regs`, stack-pointer snapshots like `rsp`, and wrappers `WRAP_CALL`/`WRAP_RET` supplied by the harness headers it includes.
- Argument/return validation is expressed through macros like `check_int_arguments`, `check_float16_arguments`, `check_m128_arguments`, `compare`, and related clear/reset helpers from `args.h`.
- Notable entry points in this file: `I`, `D`, `check_300`, `assert`, `check_400`, `make_f32_bf16`, `clear_all`, `check_all`, `check_bf16_float`, `WRAP_RET`.

## Control Flow
- The file macro-generates a large set of aggregate-return functions plus check routines. `do_test` clears prior state, invokes each case through `WRAP_RET`, and dispatches to validation helpers that decide whether the result should have come back in registers or via hidden memory.

## Dependencies
- Direct includes: `stdio.h`, `bf16-check.h`, `defines.h`, `macros.h`, `args.h`.
- Runtime behavior depends on the shared register-snapshot harness declared in `args.h` and implemented by the matching `asm-support*.S` file for the same family or subdirectory.

## Integration Points
- This translation unit plugs into the `bf16` runtime ABI harness through `do_test`/`main`, the register snapshot wrappers, and the family-specific check header that turns assertion failures into DejaGnu results.

## Risks
- These tests are tightly coupled to exact register-save layouts and stack offsets. Changes in prologue generation, wrapper conventions, or the assembly snapshot helpers can break the test even when the front-end C code still looks correct.
- Address-based stack assertions are brittle if the harness changes red-zone use, hidden arguments, or return-buffer conventions for the covered ABI mode.

## Test/Build Signals
- Primary signal is successful execution through the family harness: `do_test` completes, assertions stay quiet, and the header-provided `main` returns normally.
