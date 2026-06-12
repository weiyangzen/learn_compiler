# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512fp16/test_passing_structs.c

## Purpose
- Tests how the avx512fp16 calling convention classifies structs containing integer, floating, complex, flexible-array, or vector members.

## Important APIs/Data Structures
- The file relies on global register mirrors such as `iregs`, `fregs`, `xmm_regs`, `x87_regs`, stack-pointer snapshots like `rsp`, and wrappers `WRAP_CALL`/`WRAP_RET` supplied by the harness headers it includes.
- Argument/return validation is expressed through macros like `check_int_arguments`, `check_float16_arguments`, `check_m128_arguments`, `compare`, and related clear/reset helpers from `args.h`.
- Notable entry points in this file: `check_struct_passing1`, `check_struct_passing2`, `check_struct_passing3`, `check_struct_passing4`, `check_struct_passing6`, `check_struct_passing7`, `check_struct_passing8`, `check_struct_passing9`, `check_struct_passing10`, `check_struct_passing11`.
- Relevant aggregate definitions include `struct IntegerRegisters iregs;`, `struct FloatRegisters fregs;`, `struct int_struct`, `struct long_struct`, `struct long2_struct`, `struct long3_struct`.

## Control Flow
- Checker functions encode the expected ABI class for each aggregate shape. `do_test` builds representative values, programs the expected integer/SIMD register mirrors, invokes the checkers through the snapshot wrapper, and uses address comparisons for memory-classified aggregates.

## Dependencies
- Direct includes: `avx512fp16-xmm-check.h`, `defines.h`, `args.h`, `complex.h`.
- Runtime behavior depends on the shared register-snapshot harness declared in `args.h` and implemented by the matching `asm-support*.S` file for the same family or subdirectory.

## Integration Points
- This translation unit plugs into the `avx512fp16` runtime ABI harness through `do_test`/`main`, the register snapshot wrappers, and the family-specific check header that turns assertion failures into DejaGnu results.

## Risks
- These tests are tightly coupled to exact register-save layouts and stack offsets. Changes in prologue generation, wrapper conventions, or the assembly snapshot helpers can break the test even when the front-end C code still looks correct.
- Address-based stack assertions are brittle if the harness changes red-zone use, hidden arguments, or return-buffer conventions for the covered ABI mode.

## Test/Build Signals
- Primary signal is successful execution through the family harness: `do_test` completes, assertions stay quiet, and the header-provided `main` returns normally.
