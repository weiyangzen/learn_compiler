# Research: sources/gcc/gcc/testsuite/gcc.target/s390/signbit-1.c

## Purpose
This file is a GCC testsuite runtime-and-scan testcase named `signbit-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Binary Floating-Point. Its main purpose is to lock down the `signbit` helper patterns across floating-point modes and storage forms. The concrete callable surface in this file is `signbit_float_reg`, `signbit_float_mem`, `signbit_double_reg`, `signbit_double_mem`, `signbit_longdouble_reg`, `signbit_longdouble_mem`, `main`. Scenario-shaping options include `-O2 -march=z900 -save-temps`.

## Important APIs/data structures
Defined entry points include `signbit_float_reg`, `signbit_float_mem`, `signbit_double_reg`, `signbit_double_mem`, `signbit_longdouble_reg`, `signbit_longdouble_mem`, `main`. The builtin surface is `__builtin_signbit`, `__builtin_inff`, `__builtin_nanf`, `__builtin_inf`, `__builtin_nan`, `__builtin_infl`, `__builtin_nanl`. GCC attributes participating in semantics include `noipa`. Included headers contributing declarations or target intrinsics are `"signbit.h"`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 6 `return` site(s). Named functions participating directly are `signbit_float_reg`, `signbit_float_mem`, `signbit_double_reg`, `signbit_double_mem`, `signbit_longdouble_reg`, `signbit_longdouble_mem`, `main`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\ttceb\t`, `\ttcdb\t`, `\ttcxb\t`.

## Dependencies
DejaGNU drives it with mode `run`. Compiler-option dependencies include `-O2 -march=z900 -save-temps`. Source-level include dependencies are `"signbit.h"`. It also depends on GCC correctly parsing attributes such as `noipa`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\ttceb\t`, `\ttcdb\t`, `\ttcxb\t`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_signbit`, `__builtin_inff`, `__builtin_nanf`, `__builtin_inf`, `__builtin_nan`, `__builtin_infl`, `__builtin_nanl` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noipa` is part of the integration surface. Local fixture headers or fragments such as `"signbit.h"` tie it to sibling tests in the same directory.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `run`. Compiler options: `-O2 -march=z900 -save-temps`. Final checks: `scan-assembler-times \ttceb\t 2`, `scan-assembler-times \ttcdb\t 2`, `scan-assembler-times \ttcxb\t 2`. Assembler or dump expectations mention `\ttceb\t`, `\ttcdb\t`, `\ttcxb\t`.
