# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/bf16/m256bf16/args.h

## Purpose
- Defines the register snapshot interface used by the bf16 m256 ABI tests to compare observed call/return state against expected integer, x87, and SIMD payloads.

## Important APIs/Data Structures
- Key data structures are `XMM_T`, `X87_T`, `struct IntegerRegisters`, and `struct FloatRegisters`, which provide typed views over captured hardware registers.
- Important APIs are `snapshot`, `snapshot_ret`, `WRAP_CALL`, `WRAP_RET`, and the `clear_*` / `check_*_arguments` macros that normalize setup and validation in each runtime test.
- Relevant aggregate definitions include `struct IntegerRegisters`, `struct FloatRegisters`.

## Control Flow
- This header has no standalone execution path. It defines the wrappers, register layouts, and validation/reset macros that surrounding runtime tests expand before and after each captured call.

## Dependencies
- Direct includes: `immintrin.h`, `string.h`.
- Runtime behavior depends on the shared register-snapshot harness declared in `args.h` and implemented by the matching `asm-support*.S` file for the same family or subdirectory.

## Integration Points
- The header is a shared integration point for every runtime test in the `bf16 m256` family: all call/return scenarios use its register aliases, capture trampolines, and validation macros.

## Risks
- The unions and macros hard-code assumptions about register widths, element overlays, and calling-sequence register names. A mismatch with the assembly implementation would corrupt every dependent test.

## Test/Build Signals
- Primary signal is successful execution through the family harness: `do_test` completes, assertions stay quiet, and the header-provided `main` returns normally.
