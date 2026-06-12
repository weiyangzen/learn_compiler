# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/bf16/m512bf16/test_passing_unions.c

## Purpose
- Tests how the bf16 m512 calling convention classifies unions whose active storage overlaps integer, floating, or vector members.

## Important APIs/Data Structures
- The file relies on global register mirrors such as `iregs`, `fregs`, `xmm_regs`, `x87_regs`, stack-pointer snapshots like `rsp`, and wrappers `WRAP_CALL`/`WRAP_RET` supplied by the harness headers it includes.
- Argument/return validation is expressed through macros like `check_int_arguments`, `check_float16_arguments`, `check_m128_arguments`, `compare`, and related clear/reset helpers from `args.h`.
- Notable entry points in this file: `check_union_passing4b`, `check_union_passing5b`, `do_test`, `=`.
- Relevant aggregate definitions include `struct FloatRegisters fregs;`, `struct IntegerRegisters iregs;`, `union un1b`, `union un1bb`, `union un2b`, `union un3b`.

## Control Flow
- Control flow mirrors the struct-passing tests: unions are initialized through specific members, expected register state is loaded, wrapper calls capture the real ABI behavior, and assertions compare either register mirrors or stack placement.

## Dependencies
- Direct includes: `bf16-zmm-check.h`, `args.h`.
- Runtime behavior depends on the shared register-snapshot harness declared in `args.h` and implemented by the matching `asm-support*.S` file for the same family or subdirectory.

## Integration Points
- This translation unit plugs into the `bf16 m512` runtime ABI harness through `do_test`/`main`, the register snapshot wrappers, and the family-specific check header that turns assertion failures into DejaGnu results.

## Risks
- These tests are tightly coupled to exact register-save layouts and stack offsets. Changes in prologue generation, wrapper conventions, or the assembly snapshot helpers can break the test even when the front-end C code still looks correct.
- Address-based stack assertions are brittle if the harness changes red-zone use, hidden arguments, or return-buffer conventions for the covered ABI mode.

## Test/Build Signals
- Primary signal is successful execution through the family harness: `do_test` completes, assertions stay quiet, and the header-provided `main` returns normally.
