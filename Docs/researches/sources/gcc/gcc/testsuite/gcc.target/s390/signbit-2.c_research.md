# Research: sources/gcc/gcc/testsuite/gcc.target/s390/signbit-2.c

## Purpose
This file is a GCC testsuite runtime-and-scan testcase named `signbit-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Decimal Floating-Point. Its main purpose is to lock down the `signbit` helper patterns across floating-point modes and storage forms. The concrete callable surface in this file is `signbit_dec32_reg`, `signbit_dec32_mem`, `signbit_dec64_reg`, `signbit_dec64_mem`, `signbit_dec128_reg`, `signbit_dec128_mem`, `main`. Scenario-shaping options include `-O2 -march=z9-ec -mzarch -save-temps`.

## Important APIs/data structures
Defined entry points include `signbit_dec32_reg`, `signbit_dec32_mem`, `signbit_dec64_reg`, `signbit_dec64_mem`, `signbit_dec128_reg`, `signbit_dec128_mem`, `main`. The builtin surface is `__builtin_signbit`, `__builtin_infd32`, `__builtin_nand32`, `__builtin_infd64`, `__builtin_nand64`, `__builtin_infd128`, `__builtin_nand128`. GCC attributes participating in semantics include `noipa`. Included headers contributing declarations or target intrinsics are `"signbit.h"`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 6 `return` site(s). Named functions participating directly are `signbit_dec32_reg`, `signbit_dec32_mem`, `signbit_dec64_reg`, `signbit_dec64_mem`, `signbit_dec128_reg`, `signbit_dec128_mem`, `main`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\ttdcet\t`, `\ttdcdt\t`, `\ttdcxt\t`.

## Dependencies
DejaGNU drives it with mode `run`. Compiler-option dependencies include `-O2 -march=z9-ec -mzarch -save-temps`. Source-level include dependencies are `"signbit.h"`. It also depends on GCC correctly parsing attributes such as `noipa`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\ttdcet\t`, `\ttdcdt\t`, `\ttdcxt\t`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_signbit`, `__builtin_infd32`, `__builtin_nand32`, `__builtin_infd64`, `__builtin_nand64`, `__builtin_infd128`, `__builtin_nand128` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noipa` is part of the integration surface. Local fixture headers or fragments such as `"signbit.h"` tie it to sibling tests in the same directory.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `run`. Compiler options: `-O2 -march=z9-ec -mzarch -save-temps`. Final checks: `scan-assembler-times \ttdcet\t 2`, `scan-assembler-times \ttdcdt\t 2`, `scan-assembler-times \ttdcxt\t 2`. Assembler or dump expectations mention `\ttdcet\t`, `\ttdcdt\t`, `\ttdcxt\t`.
